# AGENTS.md

Guidance for automated coding agents and maintainers working in this repository.

## Project Snapshot

| Area | Current target |
|---|---:|
| Artifact | `com.groupon.dse:spark-metrics:4.1.2` |
| Spark | `4.1.2` / Scala suffix `_2.13` |
| Scala | `2.13.17` |
| Java | `17` |
| Dropwizard Metrics | `4.2.37` |
| Jetty | `11.0.26` |
| Netty via Spark | `4.2.7.Final` |
| ScalaTest | `3.2.19` |

## Build Commands

Always prefer the repo-local Maven settings file so the build does not depend on `~/.m2/settings.xml`:

```zsh
mvn clean install -s mvn_settings.xml -DskipTests
```

Run tests with:

```zsh
mvn clean test -s mvn_settings.xml -DskipTests=false
```

Check resolved dependency versions with quoted wildcards for `zsh`:

```zsh
mvn dependency:tree -s mvn_settings.xml '-Dincludes=org.apache.spark:*,org.scala-lang:*,io.dropwizard.metrics:*,org.eclipse.jetty:*,org.scalatest:*,org.scalactic:*,io.netty:*'
```

## Dependency Management Rules

- Use Maven's standard `dependencyManagement` in `pom.xml`.
- Keep `org.apache.spark:spark-parent_${scala.compat.version}:${spark.version}` imported as the compatibility anchor.
- Do not add or re-enable `com.hubspot.maven.plugins:dependency-management-maven-plugin`; the current build skips the inherited analyzer.
- Keep Spark dependencies in `provided` scope unless there is a deliberate packaging change.
- Declare directly used transitive modules if BasePOM dependency analysis reports them as used undeclared dependencies.
- Keep Scala artifacts on `_2.13`; do not mix `_2.11`/`_2.12` artifacts into this build.

## Maven Plugin Policy

- Keep required plugins for Scala compilation, ScalaTest, Scalastyle, packaging, sources, and Scaladoc.
- Keep Java 17-safe plugin version overrides for compiler, Surefire/Failsafe, JaCoCo, Scala, and Shade.
- Skip inherited BasePOM quality gates that are not useful for this Scala/Spark build: PMD, FindBugs, duplicate-finder, dependency-versions-check, and the HubSpot dependency-management analyzer.
- Do not add `.mvn/jvm.config` just to make legacy FindBugs/PMD run; those inherited gates are intentionally skipped.

## Source Compatibility Notes

- Scala 2.13 collections should use `scala.jdk.CollectionConverters`, not deprecated `JavaConverters`.
- ScalaTest specs use `org.scalatest.flatspec.AnyFlatSpec` and `org.scalatest.matchers.should.Matchers`.
- Dropwizard Metrics 4.x removed `Clock.CpuTimeClock`; this repo has a local `CpuTimeClock` compatibility implementation in `SparkMetric.scala`.
- Preserve the public API names: `UserMetricsSystem`, `SparkCounter`, `SparkGauge`, `SparkHistogram`, `SparkMeter`, `SparkTimer`, `ClockClass`, and `ReservoirClass`.

## Useful Files

| File | Purpose |
|---|---|
| `pom.xml` | Version properties, dependency management, dependencies, and build plugins. |
| `mvn_settings.xml` | Repo-local Maven settings used with `-s mvn_settings.xml`. |
| `README.md` | Main user-facing usage and build documentation. |
| `PURPOSE.md` | API purpose, architecture, and usage examples. |
| `SPARK_4_1_2_SCALA_2_13_UPGRADE.md` | Upgrade rationale, validation history, and dependency version notes. |
| `src/main/scala/org/apache/spark/groupon/metrics/` | Main library implementation. |
| `src/test/scala/org/apache/spark/groupon/metrics/` | ScalaTest coverage for metrics behavior. |

## Validation Checklist

Before handing off non-documentation changes:

1. Run `mvn clean install -s mvn_settings.xml -DskipTests`.
2. Run `mvn clean test -s mvn_settings.xml -DskipTests=false` when source or test behavior changes.
3. Re-check dependency trees if changing `pom.xml` dependency versions or scopes.
4. Update `README.md`, `PURPOSE.md`, or `SPARK_4_1_2_SCALA_2_13_UPGRADE.md` when build commands or supported versions change.

## Common Pitfalls

- In `zsh`, quote Maven `-Dincludes=...*...` arguments to avoid shell glob expansion errors.
- Old JaCoCo/Surefire versions can crash on Java 17; keep the BasePOM overrides in `pom.xml`.
- FindBugs 3.0.3 is not reliable with Java 17 / modern Spark bytecode; keep the inherited check skipped.
- PMD is a Java source quality gate and is not needed for this Scala-only project; keep the inherited check skipped.
- Removing explicit ScalaTest split-module dependencies can reintroduce BasePOM dependency-analysis failures.
- Avoid reformatting unrelated XML/Scala/Markdown; keep changes minimal and focused.
