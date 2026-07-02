# Purpose of `spark-metrics`

`spark-metrics` is a small Scala library that lets Spark applications publish custom application metrics through Apache Spark's own metrics system.

The library exposes user-friendly metric APIs that look like Dropwizard/Codahale metrics, while handling the Spark-specific work of moving metric updates from executors to the driver and registering them with Spark's metrics subsystem.

## Why This Repo Exists

Apache Spark already has an internal metrics system, but application code often needs to publish custom metrics such as:

| Use case | Example metric |
|---|---|
| Count application events | Number of invalid records, retries, exceptions, skipped rows |
| Track latest values | Current queue size, latest batch size, current watermark lag |
| Measure distributions | Processing latency, payload sizes, per-record transform duration |
| Measure rates | Events per second, errors per second, API calls per second |
| Time code blocks | Driver actions, executor transformations, external service calls |

Without this library, application code has to interact directly with Spark internals and Dropwizard metrics registration details. `spark-metrics` provides a simpler API and aggregates executor-side metric updates on the driver.

## Core Idea

The public API creates lightweight `SparkMetric` objects that send metric updates to a driver-side `MetricsReceiver`.

```text
Driver / Executor code
        |
        | SparkCounter.inc(), SparkGauge.set(), SparkTimer.time(), ...
        v
Spark RPC message
        |
        v
Driver-side MetricsReceiver
        |
        v
Dropwizard Metric registered with Spark's MetricsSystem
        |
        v
Spark metrics sinks / metrics endpoint
```

The metric objects are intentionally stateless. The actual aggregation state is stored in Dropwizard metric instances on the driver.

## Public API Overview

The main entry point is:

```scala
org.apache.spark.groupon.metrics.UserMetricsSystem
```

### Initialization

Call `UserMetricsSystem.initialize` once on the driver after creating the `SparkContext`, before creating metrics in distributed code.

```scala
import org.apache.spark.SparkContext
import org.apache.spark.groupon.metrics.UserMetricsSystem

val sc: SparkContext = ???
UserMetricsSystem.initialize(sc)
```

You can also provide a namespace:

```scala
UserMetricsSystem.initialize(sc, metricNamespace = "MyApplicationMetrics")
```

The namespace becomes part of the registered Spark metric source name.

## Metric Types

| API method | Returned type | Purpose |
|---|---|---|
| `UserMetricsSystem.counter(name)` | `SparkCounter` | Increment/decrement counts. |
| `UserMetricsSystem.gauge(name)` | `SparkGauge` | Publish the latest observed value. |
| `UserMetricsSystem.histogram(name)` | `SparkHistogram` | Track a distribution of values. |
| `UserMetricsSystem.meter(name)` | `SparkMeter` | Track event rates. |
| `UserMetricsSystem.timer(name)` | `SparkTimer` | Track durations and duration distributions/rates. |

## Basic Usage

### Counters

Use a counter for values that go up or down over time.

```scala
import org.apache.spark.groupon.metrics.UserMetricsSystem

lazy val invalidRecords = UserMetricsSystem.counter("invalidRecords")

rdd.foreach { record =>
  if (!isValid(record)) {
    invalidRecords.inc()
  }
}
```

You can increment or decrement by custom amounts:

```scala
invalidRecords.inc(10)
invalidRecords.dec(2)
```

### Gauges

Use a gauge for the latest value of something.

```scala
lazy val latestBatchSize = UserMetricsSystem.gauge("latestBatchSize")

stream.foreachRDD { rdd =>
  latestBatchSize.set(rdd.count())
}
```

### Histograms

Use a histogram for distributions such as payload size or batch size.

```scala
lazy val payloadBytes = UserMetricsSystem.histogram("payloadBytes")

rdd.foreach { record =>
  payloadBytes.update(record.payload.length)
}
```

A custom Dropwizard reservoir class can be supplied when needed:

```scala
import org.apache.spark.groupon.metrics.ReservoirClass

lazy val payloadBytes = UserMetricsSystem.histogram(
  "payloadBytes",
  ReservoirClass.SlidingWindow
)
```

### Meters

Use a meter to track rates.

```scala
lazy val processedRecords = UserMetricsSystem.meter("processedRecords")

rdd.foreach { record =>
  process(record)
  processedRecords.mark()
}
```

You can mark multiple events at once:

```scala
processedRecords.mark(100)
```

### Timers

Use a timer to measure elapsed time.

```scala
lazy val transformTimer = UserMetricsSystem.timer("transformDuration")

val transformed = transformTimer.time {
  expensiveTransform(input)
}
```

You can also time manually with a context:

```scala
val context = transformTimer.time()
try {
  expensiveTransform(input)
} finally {
  context.stop()
}
```

Or record a known duration:

```scala
import java.util.concurrent.TimeUnit

transformTimer.update(250, TimeUnit.MILLISECONDS)
```

## Recommended Pattern in Spark Code

Declare metrics as `lazy val`, especially inside code that may run on executors.

```scala
rdd.mapPartitions { partition =>
  lazy val recordsProcessed = UserMetricsSystem.counter("recordsProcessed")
  lazy val processingTimer = UserMetricsSystem.timer("partitionProcessingTime")

  partition.map { record =>
    processingTimer.time {
      val result = process(record)
      recordsProcessed.inc()
      result
    }
  }
}
```

Using `lazy val` avoids creating the metric before Spark has initialized the driver-side receiver and helps keep serialization behavior predictable in Spark closures.

## Example Spark Application

```scala
import org.apache.spark.{SparkConf, SparkContext}
import org.apache.spark.groupon.metrics.UserMetricsSystem

object ExampleApp {
  def main(args: Array[String]): Unit = {
    val conf = new SparkConf().setAppName("spark-metrics-example")
    val sc = new SparkContext(conf)

    UserMetricsSystem.initialize(sc)

    try {
      val input = sc.parallelize(1 to 100000)

      input.foreachPartition { partition =>
        lazy val processed = UserMetricsSystem.counter("processed")
        lazy val evenNumbers = UserMetricsSystem.counter("evenNumbers")
        lazy val processingTimer = UserMetricsSystem.timer("processingTimer")

        partition.foreach { value =>
          processingTimer.time {
            processed.inc()
            if (value % 2 == 0) {
              evenNumbers.inc()
            }
          }
        }
      }
    } finally {
      sc.stop()
    }
  }
}
```

## Viewing Metrics

Metrics are registered with Spark's metrics system. How they are consumed depends on Spark metrics configuration and enabled sinks.

In a local/default Spark UI setup, metrics may be visible through Spark's metrics JSON endpoint, commonly:

```text
http://<driver-host>:4040/metrics/json/
```

For production, configure Spark metrics sinks such as JMX, Graphite, or other supported sinks through Spark's metrics configuration.

## Important Notes

| Topic | Guidance |
|---|---|
| Initialization | Call `UserMetricsSystem.initialize(sc)` on the driver before using metrics. |
| Executors | Metrics can be used from executor code; updates are sent back to the driver. |
| Aggregation | Metrics with the same name aggregate into one driver-side Dropwizard metric. |
| Names | Use stable, descriptive names such as `records.invalid`, `batch.size`, or `api.request.duration`. |
| Spark version | This upgraded codebase targets Spark `4.1.2` and Scala `2.13.17`. |
| Dependency scope | Spark dependencies are typically `provided`; the Spark runtime supplies them. |

## Dependency Alignment

This repository manages dependency versions in `pom.xml` so the library stays aligned with Spark `4.1.2` and Scala `2.13.17`.

| Dependency family | Managed/aligned version |
|---|---:|
| Spark artifacts | `4.1.2` / `_2.13` |
| Scala | `2.13.17` |
| Dropwizard Metrics | `4.2.37` |
| Jetty | `11.0.26` |
| Netty | `4.2.7.Final` |
| Netty tcnative | `2.0.74.Final` |
| ScalaTest | `3.2.19` |

The project imports Spark `4.1.2`'s parent dependency management as the compatibility anchor. Direct dependency declarations should either omit versions or use properties managed in the top-level `dependencyManagement` section, so transitive libraries do not drift away from Spark's tested runtime set.

## Local Build

Use the repo-local Maven settings file to avoid relying on any global `~/.m2/settings.xml` configuration:

```zsh
mvn clean install -s mvn_settings.xml -DskipTests
```

For a full verification run with tests:

```zsh
mvn clean test -s mvn_settings.xml -DskipTests=false
```

This project uses Maven's standard `dependencyManagement` section and the imported Spark parent POM for version alignment. The inherited HubSpot `dependency-management-maven-plugin` analyzer is skipped, along with inherited PMD, FindBugs, duplicate-finder, and dependency-versions-check quality gates that are not needed for this Scala/Spark 4.x build.

## Maven Dependency

After publishing this artifact, downstream Spark `4.1.2` projects can depend on:

```xml
<dependency>
    <groupId>com.groupon.dse</groupId>
    <artifactId>spark-metrics</artifactId>
    <version>4.1.2</version>
</dependency>
```

## Relationship to Dropwizard Metrics

The public classes intentionally mirror familiar Dropwizard metric concepts:

| `spark-metrics` type | Dropwizard concept |
|---|---|
| `SparkCounter` | `Counter` |
| `SparkGauge` | `Gauge` |
| `SparkHistogram` | `Histogram` |
| `SparkMeter` | `Meter` |
| `SparkTimer` | `Timer` |

The difference is that `spark-metrics` objects do not keep the final metric state locally. They send updates to the driver, where the corresponding Dropwizard metric is updated and registered with Spark.

