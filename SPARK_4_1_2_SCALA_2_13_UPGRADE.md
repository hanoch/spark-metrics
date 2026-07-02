# Spark 4.1.2 / Scala 2.13.17 Upgrade Plan

This document captures the upgrade plan and implementation notes for moving `spark-metrics` from the original Spark 2.x / Scala 2.11 codebase to Spark `4.1.2` and Scala `2.13.17`.

## Goals

| Goal | Target |
|---|---|
| Spark compatibility | Spark `4.1.2` |
| Scala compatibility | Scala `2.13.17` / binary suffix `_2.13` |
| Artifact version | `com.groupon.dse:spark-metrics:4.1.2` |
| Java runtime target | Java `17`, matching Spark 4.x |
| Keep the library API stable | Preserve existing public classes such as `UserMetricsSystem`, `SparkCounter`, `SparkGauge`, `SparkHistogram`, `SparkMeter`, and `SparkTimer` |

## Version Changes

### Project Coordinates

| Item | Original | New | Reasoning |
|---|---:|---:|---|
| `project.version` | `2.0.1-SNAPSHOT` | `4.1.2` | Aligns this library artifact with the Spark version it targets, as requested. |

### Core Dependency Versions

| Property / Dependency | Original | New | Reasoning |
|---|---:|---:|---|
| `spark.version` | `2.0.1` | `4.1.2` | Primary requested Spark upgrade. Spark `4.1.2` artifacts are available for Scala `2.13`. |
| `scala.compat.version` | `2.11` | `2.13` | Spark `4.1.2` uses Scala binary version `2.13`; Maven artifact suffixes must use `_2.13`. |
| `dep.scala.version` / `scala-library` | `2.11.8` | `2.13.17` | Spark `4.1.2` parent POM uses Scala `2.13.17`; matching this avoids cross-version conflicts. |
| `dropwizard.version` / `metrics-core` | `3.1.2` | `4.2.37` | Spark `4.1.2` uses Dropwizard/Codahale Metrics `4.2.37`; this library directly integrates with Spark metrics and should use the same API level. |
| `jetty.version` / `jetty-servlet` | `8.1.14.v20131031` | `11.0.26` | Spark `4.1.2` depends on Jetty `11.0.26`. The old Jetty 8 line is obsolete and has known CVEs. |
| `scalatest.version` | `2.2.6` | `3.2.19` | ScalaTest `2.2.6` does not support Scala `2.13`. Spark `4.1.2` uses ScalaTest `3.2.19`, so the test suite is aligned to Spark. |

### Resolved Netty Versions

Spark `4.1.2` brings in the following Netty versions through Spark's dependency-management and transitive Spark dependencies:

| Dependency family | Resolved version | Scope |
|---|---:|---|
| `io.netty:netty-all` and module jars such as `netty-common`, `netty-buffer`, `netty-handler`, `netty-transport`, and `netty-codec-*` | `4.2.7.Final` | `provided` |
| Native transports such as `netty-transport-native-epoll` and `netty-transport-native-kqueue` | `4.2.7.Final` | `provided` |
| `io.netty:netty-tcnative-boringssl-static` | `2.0.74.Final` | `provided` |
| `io.netty:netty-tcnative-classes` | `2.0.74.Final` | `provided` |

### Maven Artifact Suffix Changes

| Dependency | Original Artifact | New Artifact | Reasoning |
|---|---|---|---|
| Spark Core | `spark-core_2.11` | `spark-core_${scala.compat.version}` → `spark-core_2.13` | Spark artifacts are cross-published by Scala binary version. `_2.11` is incompatible with Scala `2.13`. |
| Spark Streaming | `spark-streaming_2.11` | `spark-streaming_${scala.compat.version}` → `spark-streaming_2.13` | Required to match Spark `4.1.2` and Scala `2.13`. |
| ScalaTest | `scalatest_2.11` | `scalatest_${scala.compat.version}` → `scalatest_2.13` | Required for Scala `2.13` test compilation. |

### Dependency Management

| Change | Reasoning |
|---|---|
| Added top-level `dependencyManagement` to `pom.xml`. | Centralizes all direct and transitive version decisions instead of repeating versions in individual dependencies. |
| Imported `org.apache.spark:spark-parent_2.13:4.1.2` with `<scope>import</scope>`. | Uses Spark `4.1.2`'s own dependency-management section as the compatibility anchor for Spark transitive libraries. |
| Explicitly managed direct dependencies such as `metrics-core`, `spark-core_2.13`, `spark-streaming_2.13`, `spark-common-utils_2.13`, `scala-library`, `scala-reflect`, `jetty-servlet`, and ScalaTest modules. | Lets direct dependency declarations omit versions while still resolving to Spark/Scala-compatible versions. |
| Explicitly declared and managed ScalaTest split modules used by tests. | BasePOM's dependency analyzer reports these as directly used after migrating to ScalaTest `3.2.19`; managing and declaring them keeps dependency analysis clean. |
| Skip inherited `com.hubspot.maven.plugins:dependency-management-maven-plugin`. | Maven's built-in `dependencyManagement` plus the Spark parent POM import is sufficient for this project, and the inherited analyzer rejects valid managed exclusions. |

The dependency-management goal is that Spark-related transitive dependencies resolve to the same versions Spark `4.1.2` was built and tested with, unless this project intentionally manages a direct dependency to the same Spark-published version.

### Build Plugin Versions

| Plugin / Property | Original | New | Reasoning |
|---|---:|---:|---|
| `scala-maven-plugin` / `dep.plugin.scala.version` | `3.2.2` | `4.9.5` | Spark `4.1.2` uses `scala-maven-plugin` `4.9.5`; this version supports Scala `2.13` and modern JDK builds better than the original plugin. |
| `maven-compiler-plugin` / `dep.plugin.compiler.version` | inherited BasePOM `3.5.1` | `3.14.1` | The original compiler plugin predates Java `17`. Spark `4.1.2` uses `3.14.1`, which is Java 17-aware. |
| `maven-surefire-plugin` / `dep.plugin.surefire.version` | inherited BasePOM `2.19.1` | `3.5.3` | The original Surefire version predates Java `17`. Spark `4.1.2` uses `3.5.3`, which is safer for modern JVM test execution. |
| `maven-failsafe-plugin` / `dep.plugin.failsafe.version` | inherited BasePOM `2.19.1` | `3.5.3` | Kept aligned with Surefire for Java `17` integration-test compatibility. |
| `jacoco-maven-plugin` / `dep.plugin.jacoco.version` | inherited BasePOM `0.7.6.201602180812` | `0.8.11` | The inherited JaCoCo agent crashes on Java `17` during test startup. `0.8.11` is the Java 17-compatible version used in the reference repos. |
| `scalatest-maven-plugin` | `1.0` | `2.2.0` | Newer ScalaTest Maven plugin is compatible with ScalaTest 3.x. Spark `4.1.2` also uses this version. |
| `scalastyle-maven-plugin` | `0.6.0` | `1.0.0` | Spark `4.1.2` uses Scalastyle plugin `1.0.0`; the old plugin predates Scala `2.13`. |
| `maven-shade-plugin` / `dep.plugin.shade.version` | inherited old BasePOM version | `3.6.0` | Spark `4.1.2` uses Shade `3.6.0`; newer Shade is safer with Java 17-era bytecode and dependency metadata. |
| Inherited BasePOM PMD / FindBugs / duplicate-finder / dependency-versions-check quality gates | enabled or inherited from BasePOM | skipped | These checks are not required to compile/package/install this Scala library. PMD targets Java source, FindBugs 3.0.3 cannot parse modern Java/Spark bytecode reliably, and duplicate/dependency-version checks are noisy for Spark's provided runtime dependency set. Maven dependency analysis remains enabled. |

### Java Target

| Property | Original | New | Reasoning |
|---|---:|---:|---|
| `project.build.targetJdk` | `1.8` | `17` | Spark `4.1.2` targets Java `17`. Building the library with Java `17` avoids runtime and bytecode compatibility mismatches. |

## Source Code Changes Needed

| File | Change | Reasoning |
|---|---|---|
| `src/main/scala/org/apache/spark/groupon/metrics/MetricsReceiver.scala` | Replace `scala.collection.JavaConverters.mapAsScalaConcurrentMapConverter` with `scala.jdk.CollectionConverters.ConcurrentMapHasAsScala`. | `JavaConverters` is deprecated in Scala `2.13`; `scala.jdk.CollectionConverters` is the supported replacement. The specific import avoids the repository's wildcard-import Scalastyle warning. |
| `src/main/scala/org/apache/spark/groupon/metrics/SparkMetric.scala` | Replace the removed `Clock.CpuTimeClock` reference with a local `CpuTimeClock` implementation and keep `ClockClass.CpuTime` pointing to it. | Dropwizard Metrics `4.x` no longer ships `Clock.CpuTimeClock`. Keeping `ClockClass.CpuTime` preserves the existing `spark-metrics` API while restoring CPU-time behavior with `ThreadMXBean`, falling back to `System.nanoTime()` when CPU time is unavailable. |
| `src/test/scala/org/apache/spark/groupon/metrics/MetricsReceiverTest.scala` | Replace `FlatSpec`/old `Matchers` imports with `AnyFlatSpec` and `org.scalatest.matchers.should.Matchers`. | ScalaTest 3.2 moved/modernized styles and matchers. This keeps the existing FlatSpec-style test syntax with the supported API. |
| `src/test/scala/org/apache/spark/groupon/metrics/SparkMetricTest.scala` | Same ScalaTest migration as above. | Required for ScalaTest `3.2.19` compatibility. |
| `src/test/scala/org/apache/spark/groupon/metrics/UserMetricsSystemTest.scala` | Same ScalaTest migration as above. | Required for ScalaTest `3.2.19` compatibility. |

## Compatibility Reasoning

### Spark and Scala Must Be Upgraded Together

Spark artifacts are cross-built for specific Scala binary versions. The original project used Spark `2.0.1` artifacts with the `_2.11` suffix. Spark `4.1.2` is published for Scala `2.13`, so all direct Spark dependencies and Scala test libraries must move to `_2.13` artifacts.

Using a Scala `2.11` Spark artifact with Scala `2.13.17` would produce binary incompatibilities at compile time and runtime.

### Dropwizard Metrics Must Match Spark

This library creates and registers Dropwizard/Codahale `Metric` instances with Spark's metrics subsystem. Since Spark `4.1.2` uses `io.dropwizard.metrics:metrics-core:4.2.37`, this project should use the same major/minor version to avoid type incompatibilities when metrics objects are passed into Spark internals.

### Java 17 Alignment

Spark 4.x requires a modern Java baseline. Spark `4.1.2` declares Java `17` in its parent POM. Keeping this library at Java 8 while depending on Spark 4.x is not a good target because the Spark APIs and transitive dependencies are built for Java 17-era runtimes.

### Test Framework Upgrade

ScalaTest `2.2.6` was appropriate for Scala `2.11`, but it is too old for Scala `2.13`. ScalaTest `3.2.19` is the version used by Spark `4.1.2`, making it the safest target for test compatibility.

### Jetty Upgrade

The original Jetty `8.1.14.v20131031` dependency was included because Spark 2.x exposed package-private metrics internals and the project mirrors Spark package namespaces. Spark `4.1.2` uses Jetty `11.0.26`; using that same version avoids mixing old servlet/Jetty APIs with Spark 4.x internals and removes many known vulnerabilities from the old Jetty 8 dependency tree.

## Reference Inputs Used

| Source | Usage |
|---|---|
| Spark `4.1.2` Maven metadata / local Maven POMs | Verified Spark `4.1.2` versions for Scala, Dropwizard Metrics, Jetty, ScalaTest, and key plugins. |
| `/Users/hano4470/devtopia/arcgis-velocity-online/pom.xml` | Compared Spark `4.1.2` and Scala `2.13.17` properties used in an existing repo. |
| `/Users/hano4470/devtopia/arcgis-velocity-services/pom.xml` | Compared Spark `4.1.2`, Scala `2.13.17`, Java `17`, and plugin versions used in an existing repo. |

## Validation Plan

Run from the repository root:

```zsh
mvn clean install -s mvn_settings.xml -DskipTests
```

Run the full test suite with:

```zsh
mvn clean test -s mvn_settings.xml -DskipTests=false
```

If only compilation is needed while iterating:

```zsh
mvn clean test-compile -s mvn_settings.xml
```

Recommended follow-up checks:

| Check | Purpose |
|---|---|
| `mvn clean test -s mvn_settings.xml -DskipTests=false` | Confirms main/test compilation and ScalaTest execution using the repo-local Maven settings. |
| `mvn dependency:tree -s mvn_settings.xml '-Dincludes=org.apache.spark:*,org.scala-lang:*,io.dropwizard.metrics:*,org.eclipse.jetty:*,org.scalatest:*,org.scalactic:*,io.netty:*'` | Confirms the resolved versions are Spark `4.1.2`, Scala `2.13.17`, Dropwizard `4.2.37`, Jetty `11.0.26`, ScalaTest/Scalactic `3.2.19`, and Netty `4.2.7.Final`. |
| Downstream integration test with Spark runtime | Confirms `UserMetricsSystem.initialize` and dynamic metric registration still work with Spark `4.1.2` at runtime. |

## Validation Results

The upgraded project was validated locally on Java `17.0.10`.

| Command | Result | Notes |
|---|---|---|
| `mvn clean test -DskipTests=false` | Passed | ScalaTest executed `28` tests successfully against Spark `4.1.2`. |
| `mvn package -DskipTests` | Passed | Built `target/spark-metrics-4.1.2.jar` plus test/source jars. |
| `mvn dependency:tree '-Dincludes=org.apache.spark:*,org.scala-lang:*,io.dropwizard.metrics:*,org.eclipse.jetty:*,org.scalatest:*,org.scalactic:*'` | Passed | Confirmed Spark `_2.13` `4.1.2`, Scala `2.13.17`, Dropwizard Metrics `4.2.37`, Jetty `11.0.26`, and ScalaTest/Scalactic `3.2.19`. |
| `mvn dependency:tree '-Dincludes=io.netty:*'` | Passed | Confirmed Netty module jars resolve to `4.2.7.Final` and Netty tcnative artifacts resolve to `2.0.74.Final`. |
| `mvn -s mvn_settings.xml help:effective-pom -Doutput=target/effective-pom.xml -DskipTests` | Passed | Used to verify inherited BasePOM quality-gate plugins are configured as skipped where this build does not need them. |

Resolved key dependencies:

| Dependency | Resolved Version |
|---|---:|
| `org.apache.spark:spark-core_2.13` | `4.1.2` |
| `org.apache.spark:spark-streaming_2.13` | `4.1.2` |
| `org.scala-lang:scala-library` | `2.13.17` |
| `org.scala-lang:scala-reflect` | `2.13.17` |
| `io.dropwizard.metrics:metrics-core` | `4.2.37` |
| `org.eclipse.jetty:jetty-servlet` | `11.0.26` |
| `org.scalatest:scalatest_2.13` | `3.2.19` |
| `org.scalactic:scalactic_2.13` | `3.2.19` |
| `io.netty:netty-all` | `4.2.7.Final` |
| `io.netty:netty-tcnative-boringssl-static` | `2.0.74.Final` |

## Notes for Downstream Consumers

After publishing this upgraded artifact, downstream repositories should update their dependency to:

```xml
<dependency>
    <groupId>com.groupon.dse</groupId>
    <artifactId>spark-metrics</artifactId>
    <version>4.1.2</version>
</dependency>
```

They should not use the old `2.0.1-SNAPSHOT` artifact with Spark `4.1.2` because it was compiled against Spark `_2.11` artifacts and Scala `2.11`.

