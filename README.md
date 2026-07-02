# spark-metrics

A Scala library that exposes a simple custom metrics API for [Apache Spark](https://spark.apache.org/) applications.

`spark-metrics` lets application code use APIs similar to [Dropwizard/Codahale Metrics](https://metrics.dropwizard.io/) while publishing metrics through Spark's built-in metrics system. Metric updates can be emitted from the driver or executors, aggregated on the driver, and exposed through Spark metrics sinks such as the metrics JSON endpoint, JMX, Graphite, or other configured Spark sinks.

## Supported Runtime

This branch targets the Spark 4.x runtime line.

| Component | Version |
|---|---:|
| Spark | `4.1.2` |
| Scala | `2.13.17` |
| Scala binary suffix | `_2.13` |
| Java target/runtime | `17` |
| Dropwizard Metrics | `4.2.37` |
| Netty, via Spark | `4.2.7.Final` |
| Jetty, via Spark | `11.0.26` |

Dependency versions are managed in `pom.xml` through `dependencyManagement`, with Spark `4.1.2`'s parent POM imported as the compatibility anchor. This keeps transitive Spark libraries aligned with the versions Spark itself was built and tested with.

## Build

Use the repo-local Maven settings file so local builds do not depend on `~/.m2/settings.xml` mirrors or profiles:

```zsh
mvn clean install -s mvn_settings.xml -DskipTests
```

Run the full test suite with:

```zsh
mvn clean test -s mvn_settings.xml -DskipTests=false
```

The project uses standard Maven `dependencyManagement` in `pom.xml`; the inherited HubSpot `dependency-management-maven-plugin` analyzer is skipped because the Spark parent POM import is the compatibility source of truth.

The active build keeps the plugins needed for Scala compilation, ScalaTest execution, Scalastyle, packaging, sources, and Scaladoc. Legacy BasePOM quality gates that are not useful for this Scala/Spark 4.x build are skipped: PMD, FindBugs, duplicate-finder, dependency-versions-check, and the HubSpot dependency-management analyzer.

## Maven Dependency

After this artifact is published, Spark `4.1.2` applications can depend on:

```xml
<dependency>
    <groupId>com.groupon.dse</groupId>
    <artifactId>spark-metrics</artifactId>
    <version>4.1.2</version>
</dependency>
```

Spark dependencies in this project are marked `provided`; the running Spark distribution supplies Spark itself and its runtime dependency set.

## Usage

Import the entry point in your Spark application:

```scala
import org.apache.spark.groupon.metrics.UserMetricsSystem
```

Initialize the metrics receiver on the driver after creating the `SparkContext` and before creating metric instances:

```scala
import org.apache.spark.{SparkConf, SparkContext}
import org.apache.spark.groupon.metrics.UserMetricsSystem

val conf = new SparkConf().setAppName("my-spark-app")
val sparkContext = new SparkContext(conf)

UserMetricsSystem.initialize(sparkContext, "MyMetricNamespace")
```

The namespace is used in the Spark metric source name. If omitted, the default namespace is `UserMetrics`.

### Create Metrics

Declare metrics as `lazy val`, especially when they are referenced from Spark closures. This delays metric creation until the Spark driver-side receiver has been initialized and helps avoid serialization/initialization issues in executor code.

```scala
lazy val counter: SparkCounter = UserMetricsSystem.counter("MyCounter")

lazy val gauge: SparkGauge = UserMetricsSystem.gauge("MyGauge")

lazy val histogram: SparkHistogram = UserMetricsSystem.histogram("MyHistogram")

lazy val meter: SparkMeter = UserMetricsSystem.meter("MyMeter")

lazy val timer: SparkTimer = UserMetricsSystem.timer("MyTimer")
```

Metric names uniquely identify metrics. Do not reuse the same name for different metric types; for example, do not create both a `SparkCounter` and a `SparkHistogram` named `records`.

### Counter

Use a counter to increment or decrement event counts.

```scala
lazy val invalidRecords = UserMetricsSystem.counter("records.invalid")

rdd.foreach { record =>
  if (!isValid(record)) {
    invalidRecords.inc()
  }
}
```

### Gauge

Use a gauge to publish the most recently observed value.

```scala
lazy val latestBatchSize = UserMetricsSystem.gauge("batch.latestSize")

stream.foreachRDD { rdd =>
  latestBatchSize.set(rdd.count())
}
```

### Histogram

Use a histogram to track a value distribution.

```scala
lazy val payloadBytes = UserMetricsSystem.histogram("payload.bytes")

rdd.foreach { record =>
  payloadBytes.update(record.payload.length)
}
```

### Meter

Use a meter to track event rates.

```scala
lazy val processedRecords = UserMetricsSystem.meter("records.processed")

rdd.foreach { record =>
  process(record)
  processedRecords.mark()
}
```

### Timer

Use a timer to measure elapsed durations.

```scala
lazy val transformTimer = UserMetricsSystem.timer("transform.duration")

val result = transformTimer.time {
  expensiveTransform(input)
}
```

You can also use an explicit timing context:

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

## Example Spark Application

```scala
import org.apache.spark.{SparkConf, SparkContext}
import org.apache.spark.groupon.metrics.UserMetricsSystem

object MetricsExample {
  def main(args: Array[String]): Unit = {
    val conf = new SparkConf().setAppName("metrics-example")
    val sc = new SparkContext(conf)

    UserMetricsSystem.initialize(sc, "ExampleMetrics")

    try {
      sc.parallelize(1 to 100000).foreachPartition { partition =>
        lazy val processed = UserMetricsSystem.counter("records.processed")
        lazy val evenNumbers = UserMetricsSystem.counter("records.even")
        lazy val processingTimer = UserMetricsSystem.timer("records.processingTime")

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

## Viewing and Publishing Metrics

This library integrates with Spark's metrics system. In a local/default Spark UI setup, metrics are commonly visible at Spark's metrics JSON endpoint:

```text
http://<driver-host>:4040/metrics/json/
```

Metrics from this library are published using a key like:

```text
<appName>.<metricNamespace>.<metricName>
```

These metric JSONs look something like this:

```json
application_1454970304040_0030.driver.MyAppName.MyMetricNamespace.MyTimer: {
    count: 4748,
    max: 21683.55228,
    mean: 662.7780978119895,
    min: 434.211779,
    p50: 622.795788,
    p75: 672.358402,
    p95: 1146.214833,
    p98: 1146.214833,
    p99: 1146.214833,
    p999: 1572.286154,
    stddev: 163.37016417936547,
    m15_rate: 0.06116903443100036,
    m1_rate: 0.019056182723172856,
    m5_rate: 0.051904011476711955,
    mean_rate: 0.06656686539563786,
    duration_units: "milliseconds",
    rate_units: "calls/second"
}
```

Other methods of publishing these metrics are available by configuring Spark metrics sinks. See Spark's [monitoring and instrumentation documentation](https://spark.apache.org/docs/latest/monitoring.html#metrics) and the Spark [`metrics.properties.template`](https://github.com/apache/spark/blob/master/conf/metrics.properties.template).


## How It Works

This library is implemented using a combination of Spark's internal RPC APIs and the Dropwizard APIs. The Dropwizard APIs are used on the driver to aggregate metrics that get collected across different executors and the driver. Spark itself uses the Dropwizard library for some of its own metrics, so this library integrates with Spark's existing metrics system to report user metrics alongside Spark's built-in metrics.

When a `SparkMetric` instance is created in an executor or the driver, it sets up a connection to the [`MetricsReceiver`](src/main/scala/org/apache/spark/groupon/metrics/MetricsReceiver.scala) on the driver, which gets set up by the call to `UserMetricsSystem.initialize`. Whenever a metric is collected (e.g. calling `meter.mark()`, `gauge.set(x)`, etc.), that value is sent to the `MetricsReceiver`, which uses those values to update its corresponding stateful Dropwizard `Metric` instance. A `SparkMetric` instance is stateless, in that there are no actual values stored there - its only functionality is to send values to the `MetricsReceiver`. A metric is uniquely identified by its name, so, for example, all values sent by instances of a `SparkHistogram` named `MyHistogram` will get aggregated on the `MetricsReceiver` in a single instance of a Dropwizard `Histogram` that corresponds to `MyHistogram`.

Metrics are sent to the `MetricsReceiver` using a [`MetricMessage`](src/main/scala/org/apache/spark/groupon/metrics/MetricMessage.scala), which contains the actual metric value and metadata about that metric. This metadata contains information that determines how its corresponding Dropwizard metric will be instantiated in the `MetricsReceiver`. For example, a `MetricMessage` for a `SparkHistogram` contains not only the metric value and name, but also the Dropwizard `Reservoir` class used to determine what kind of windowing behavior the histogram will have. Having this metadata allows for metrics to be created dynamically during runtime, rather than having to define them all beforehand. This can, for example, enable the creation of a `Meter` which is named after an `Exception`, where what the `Exception` instance could be doesn't need to be known ahead of time:
```scala
UserMetricsSystem.meter(s"exceptionRate.${exception.getClass.getSimpleName}")
```

## Additional Documentation

| Document | Purpose |
|---|---|
| [`PURPOSE.md`](PURPOSE.md) | API purpose, architecture, and additional examples. |
| [`SPARK_4_1_2_SCALA_2_13_UPGRADE.md`](SPARK_4_1_2_SCALA_2_13_UPGRADE.md) | Upgrade plan, version rationale, dependency-management notes, and validation history. |
| [`AGENTS.md`](AGENTS.md) | Concise guidance for future automated/code-agent work in this repository. |

## Troubleshooting

* A `NotInitializedException` is thrown:

  The most likely reason is that `UserMetricsSystem.initialize` was not called on the driver before a `SparkMetric` instance was created. A `SparkMetric` instance needs to connect to the `MetricsReceiver` when instantiated, so if `initialize` was not invoked, there is no `MetricsReceiver` to connect to. Another likely reason is that the `SparkMetric` instance was not declared `lazy`. This is important because, even if `initialize` was called on the driver, there's no guarantee that the `SparkMetric` instance will be instantiated on a remote JVM after the `MetricsReceiver` is set up. The only way to have this guarantee is to delay instantiating the `SparkMetric` until it is actually used by the application, which means that these need to be `lazy`. This isn't the most user-friendly API, so future work will aim to not require these `lazy` declarations.

* A `SparkContextNotFoundException` is thrown:

  This can happen if `UserMetricsSystem.initialize` is called before a `SparkContext` exists. This error can also happen if a `SparkMetric` instance isn't declared `lazy` and is instantiated as a field on the driver singleton object. A broken example:
  ```scala
  object OffsetMigrationTool {
    val myHistogram = UserMetricsSystem.histogram("MyHistogram")

    def main(args: Array[String]) {
      val sc = new SparkContext()
      UserMetricsSystem.initialize(sc)
      // Rest of driver code...
    }
  }
  ```

  `myHistogram` above needs to instead be declared `lazy`:
  ```scala
  lazy val myHistogram = UserMetricsSystem.histogram("MyHistogram")
  ```

