# Maven plugin and dependency version audit

Generated 2026-12-31 17:26:12 from the repository's own build metadata by the version-audit
scripts (`step1_coords.py` harvests coordinates from the POMs, `step2_download.py`
fetches the repository metadata, `step3_doc.py` renders this file).

## How this was produced

1. **Declared coordinates and pinned versions** are parsed out of this repository's
   `pom.xml` files. Nothing below is typed in by hand, so a row cannot drift from
   what the build actually says.
2. **Latest versions** are read from each coordinate's `maven-metadata.xml` - the very
   file a Maven client consults to decide what is available. This is the authoritative
   repository index (the same data a browser view such as `mvnrepository.com` renders).
3. **Repository roots were not reconstructed**: they were harvested from the
   `Downloading/Downloaded from <repo>:` lines Maven itself wrote to its log, then
   reduced to the repository root by stripping the coordinate path that step1 parsed
   out of the POMs.
4. **Every response is content-checked**: the `<groupId>`/`<artifactId>` inside a
   fetched metadata file must equal the coordinate that was asked for, or the hit is
   discarded. A permissive error page cannot masquerade as a result.
5. **`in use` comes from Maven's own `dependency:list`**, so BOM-managed rows show the
   version really resolved rather than a guess about the BOM.

Repositories consulted (as declared by the build itself):

| Repository | Root used for metadata lookups |
| --- | --- |
| `central` | `https://repo.maven.apache.org/maven2` |
| `jitpack.io` | `https://jitpack.io` |

Any row can be re-checked directly:

```
<repo root>/<groupId with '.' replaced by '/'>/<artifactId>/maven-metadata.xml
```

Reading the version columns ("latest" is ambiguous, so all three are given):

| Column | Meaning |
| --- | --- |
| `pinned` | version the build declares (`${...}` placeholders resolved) |
| `in use` | version Maven actually resolved; differs from `pinned` when a BOM/parent decides |
| `release (repo)` | the `<release>` element the repository publishes |
| `latest plain` | highest version whose every dot component is purely numeric |
| `latest any` | highest version overall, qualifiers such as `-alpha`/`-rc` included |
| verdict | `current`, **behind**, *pre-release/qualified pin*, *unpinned*, *ahead of repo*, *not found* |

## 1. Maven build plugins

Plugins bound by `<build><plugins>` / `<pluginManagement>` across the reactor. A plugin
that declares no version is pinned by a parent's `pluginManagement`; the version Maven
actually bound is then taken from its own effective-POM output rather than omitted.

| Plugin | pinned | release (repo) | latest plain | latest any | verdict | repo |
| --- | --- | --- | --- | --- | --- | --- |
| `io.spring.javaformat:spring-javaformat-maven-plugin` | `0.0.48` *(declared as* `${io.spring.javaformat.version}`*)* | `0.0.48` | `0.0.48` | `0.0.48` | current | central |
| `org.apache.maven.plugins:maven-checkstyle-plugin` | `3.6.0` | `3.6.0` | `3.6.0` | `3.6.0` | current | central |
| `org.apache.maven.plugins:maven-compiler-plugin` | `3.16.0` | `4.0.0-beta-5` | `3.16.0` | `4.0.0-beta-5` | current | central |
| `org.apache.maven.plugins:maven-gpg-plugin` | `3.2.8` | `3.2.8` | `3.2.8` | `3.2.8` | current | central |
| `org.apache.maven.plugins:maven-javadoc-plugin` | `3.12.0` | `3.12.0` | `3.12.0` | `3.12.0` | current | central |
| `org.apache.maven.plugins:maven-source-plugin` | `3.4.0` | `4.0.0-beta-2` | `3.5.0` | `4.0.0-beta-2` | **behind** | central |
| `org.codehaus.gmaven:groovy-maven-plugin` | `2.1.1` | `2.1.1` | `2.1.1` | `2.1.1` | current | central |
| `org.codehaus.mojo:flatten-maven-plugin` | `1.8.0` | `1.10.2` | `1.10.2` | `1.10.2` | **behind** | central |
| `org.codehaus.mojo:versions-maven-plugin` | `2.25.1` | `2.26.0` | `2.26.0` | `2.26.0` | **behind** | central |
| `org.graalvm.buildtools:native-maven-plugin` | `1.1.21` *(inherited from a parent)* | `1.1.21` | `1.1.21` | `1.1.21` | current | central |
| `org.jacoco:jacoco-maven-plugin` | `0.8.16` | `0.8.16` | `0.8.16` | `0.8.16` | current | central |
| `org.sonatype.central:central-publishing-maven-plugin` | `0.12.0` | `0.12.0` | `0.12.0` | `0.12.0` | current | central |
| `org.springframework.boot:spring-boot-maven-plugin` | `4.2.1` *(inherited from a parent)* | `4.2.1` | `4.2.1` | `4.2.1` | current | central |

Behind the latest plain release:

- `org.apache.maven.plugins:maven-source-plugin`: pinned `3.4.0`, latest plain `3.5.0`
- `org.codehaus.mojo:flatten-maven-plugin`: pinned `1.8.0`, latest plain `1.10.2`
- `org.codehaus.mojo:versions-maven-plugin`: pinned `2.25.1`, latest plain `2.26.0`

## 2. Version properties

Each version property the build declares, the coordinate it drives, and where that
coordinate stands against the repository.

| Property | pinned | drives | release (repo) | latest plain | latest any | verdict |
| --- | --- | --- | --- | --- | --- | --- |
| `sprindoc-openapi.version` | `3.2.0` | `org.springdoc:springdoc-openapi-starter-webflux-ui` | `3.3.1` | `3.3.1` | `3.3.1` | **behind** |
| `ageris-openfeature.version` | `0.7.0` | `io.github.lichtsinn:ageris-openfeature` | `0.7.0` | `0.7.0` | `0.7.0` | current |
| `cloudbees-openfeature.version` | `1.0.1` | `com.cloudbees.openfeature:cloudbees-openfeature-provider` | `1.0.1` | `1.0.1` | `1.0.1` | current |
| `confidence-openfeature.version` | `0.7.0` | `com.spotify.confidence:openfeature-provider` | `0.7.0` | `0.7.0` | `0.7.0` | current |
| `configcat.version` | `0.2.1` | `dev.openfeature.contrib.providers:configcat` | `0.2.1` | `0.2.1` | `0.2.1` | current |
| `configdirector-openfeature.version` | `1.4.0` | `com.configdirector:configdirector-openfeature-server-provider` | `1.4.0` | `1.4.0` | `1.4.0` | current |
| `datadog-openfeature.version` | `1.68.2` | `com.datadoghq:dd-openfeature` | `1.70.0` | `1.70.0` | `1.70.0` | **behind** |
| `devcycle-openfeature.version` | `2.10.1` | `com.devcycle:java-server-sdk` | `2.10.1` | `2.10.1` | `2.10.1` | current |
| `env-var.version` | `0.0.12` | `dev.openfeature.contrib.providers:env-var` | `0.0.12` | `0.0.12` | `0.0.12` | current |
| `featbit-java-sdk.version` | `1.5.0` | `co.featbit:featbit-java-sdk` | `1.6.0` | `1.6.0` | `1.6.0` | **behind** |
| `featbit-openfeature.version` | `1.0.0` | `co.featbit:featbit-openfeature-provider-java-server` | `2.0.1` | `2.0.1` | `2.0.1` | **behind** |
| `featureflip-openfeature.version` | `0.2.2` | `io.featureflip:featureflip-openfeature` | `0.2.3` | `0.2.3` | `0.2.3` | **behind** |
| `flagd.version` | `0.15.0` | `dev.openfeature.contrib.providers:flagd` | `0.15.1` | `0.15.1` | `0.15.1` | **behind** |
| `flagsmith-java-client.version` | `8.4.0` | `com.flagsmith:flagsmith-java-client` | `8.6.0` | `8.6.0` | `8.6.0` | **behind** |
| `flagsmith.version` | `0.0.13` | `dev.openfeature.contrib.providers:flagsmith` | `0.0.13` | `0.0.13` | `0.0.13` | current |
| `flipt.version` | `0.1.4` | `dev.openfeature.contrib.providers:flipt` | `0.1.4` | `0.1.4` | `0.1.4` | current |
| `gcp.version` | `0.0.2` | `dev.openfeature.contrib.providers:gcp` | `0.0.2` | `0.0.2` | `0.0.2` | current |
| `go-feature-flag.version` | `2.0.2` | `dev.openfeature.contrib.providers:go-feature-flag` | `2.3.0` | `2.3.0` | `2.3.0` | **behind** |
| `google-cloud-parametermanager.version` | `0.46.0` | `com.google.cloud:google-cloud-parametermanager` | `0.50.0` | `0.50.0` | `0.50.0` | **behind** |
| `google-cloud-secretmanager.version` | `2.102.0` | `com.google.cloud:google-cloud-secretmanager` | `2.106.0` | `2.106.0` | `2.106.0` | **behind** |
| `growthbook-provider.version` | `0.0.2` | `com.github.growthbook:growthbook-openfeature-provider-java` | `0.0.2` | `0.0.2` | `0.0.2` | current |
| `growthbook-sdk-java.version` | `0.12.0` | `com.github.growthbook:growthbook-sdk-java` | `0.13.2` | `0.13.2` | `0.13.2` | **behind** |
| `io.spring.javaformat.version` | `0.0.48` | `io.spring.javaformat:spring-javaformat-checkstyle`, `io.spring.javaformat:spring-javaformat-maven-plugin` | `0.0.48` | `0.0.48` | `0.0.48` | current |
| `json.version` | `20260814` | `org.json:json` | `20261213` | `20261213` | `20261213` | **behind** |
| `jsonlogic-eval-provider.version` | `1.3.0` | `dev.openfeature.contrib.providers:jsonlogic-eval-provider` | `1.3.0` | `1.3.0` | `1.3.0` | current |
| `kameleoon-client-java.version` | `4.25.0` | `com.kameleoon:kameleoon-client-java` | `4.28.1` | `4.28.1` | `4.28.1` | **behind** |
| `kameleoon-openfeature.version` | `0.0.1` | `com.kameleoon:kameleoon-openfeature-java` | `0.0.1` | `0.0.1` | `0.0.1` | current |
| `launchdarkly-java-server-sdk.version` | `7.17.5` | `com.launchdarkly:launchdarkly-java-server-sdk` | `7.20.0` | `7.20.0` | `7.20.0` | **behind** |
| `launchdarkly-openfeature.version` | `2.0.0` | `com.launchdarkly:launchdarkly-openfeature-serverprovider` | `2.1.0` | `2.1.0` | `2.1.0` | **behind** |
| `mixpanel-openfeature.version` | `0.2.0` | `com.mixpanel:mixpanel-java-openfeature` | `0.3.1` | `0.3.1` | `0.3.1` | **behind** |
| `multiprovider.version` | `0.0.3` | `dev.openfeature.contrib.providers:multiprovider` | `0.0.3` | `0.0.3` | `0.0.3` | current |
| `octopusdeploy-openfeature.version` | `2.1.0` | `com.octopus.openfeature:octopus-openfeature-provider` | `2.1.0` | `2.1.0` | `2.1.0` | current |
| `ofrep.version` | `0.0.2` | `dev.openfeature.contrib.providers:ofrep` | `0.0.2` | `0.0.2` | `0.0.2` | current |
| `okhttp.version` | `5.5.1` | `com.squareup.okhttp3:okhttp-bom` | `5.5.1` | `5.5.1` | `5.5.1` | current |
| `optimizely-sdk.version` | `4.7.0` | `com.optimizely.ab:core-api`, `com.optimizely.ab:core-httpclient-impl` | `4.7.0` | `4.7.0` | `4.7.0` | current |
| `optimizely.version` | `1.0.0` | `dev.openfeature.contrib.providers:optimizely` | `1.0.0` | `1.0.0` | `1.0.0` | current |
| `sdk.version` | `1.23.0` | `dev.openfeature:sdk` | `1.23.0` | `1.23.0` | `1.23.0` | current |
| `split-java-client.version` | `4.19.1` | `io.split.client:java-client` | `4.19.1` | `4.19.1` | `4.19.1` | current |
| `split-openfeature.version` | `1.2.2` | `io.split.openfeature:split-openfeature-provider` | `1.3.0` | `1.3.0` | `1.3.0` | **behind** |
| `spring-boot.version` | `4.2.1` | `org.springframework.boot:spring-boot-dependencies` | `4.2.1` | `4.2.1` | `4.2.1` | current |
| `statsig.version` | `0.2.1` | `dev.openfeature.contrib.providers:statsig` | `0.2.1` | `0.2.1` | `0.2.1` | current |
| `superposition-openfeature.version` | `0.118.2` | `io.juspay.superposition:openfeature-provider` | `0.122.0` | `0.122.0` | `0.122.0` | **behind** |
| `unleash-client-java.version` | `12.3.2` | `io.getunleash:unleash-client-java` | `12.3.3` | `12.3.3` | `12.3.3` | **behind** |
| `unleash.version` | `0.1.3-alpha` | `dev.openfeature.contrib.providers:unleash` | `0.1.3-alpha` | *n/a* | `0.1.3-alpha` | current |
| `vwo-fme-java-sdk.version` | `1.65.0` | `com.vwo.sdk:vwo-fme-java-sdk` | `1.85.0` | `1.85.0` | `1.85.0` | **behind** |
| `vwo-openfeature.version` | `1.0.0` | `com.vwo.sdk:vwo-openfeature-provider-java` | `1.0.0` | `1.0.0` | `1.0.0` | current |

### Build properties that are not artifact versions

| Where | Property | value |
| --- | --- | --- |
| `aggregate-report/pom.xml` | `sonar.coverage.jacoco.xmlReportPaths` | ${basedir}/target/site/jacoco-aggregate/jacoco.xml |
| `examples/pom.xml` | `revision` | 4.2.0-SNAPSHOT |
| `examples/pom.xml` | `spring-boot-openfeature.version` | 4.2.0-SNAPSHOT *(declared as* `${revision}`*)* |
| `pom.xml` | `jacoco.instruction.minimum` | 0.0 |
| `pom.xml` | `java.version` | 17 |
| `pom.xml` | `maven.compiler.source` | 17 *(declared as* `${java.version}`*)* |
| `pom.xml` | `maven.compiler.target` | 17 *(declared as* `${java.version}`*)* |
| `pom.xml` | `project.build.sourceEncoding` | UTF-8 |
| `pom.xml` | `revision` | 4.2.0-SNAPSHOT |
| `spring-boot-openfeature-autoconfigure/pom.xml` | `jacoco.instruction.minimum` | 0.97 |
| `spring-boot-starter-openfeature-ageris/pom.xml` | `jacoco.instruction.minimum` | 1.00 |
| `spring-boot-starter-openfeature-cloudbees/pom.xml` | `jacoco.instruction.minimum` | 1.00 |
| `spring-boot-starter-openfeature-confidence/pom.xml` | `jacoco.instruction.minimum` | 1.00 |
| `spring-boot-starter-openfeature-configcat/pom.xml` | `jacoco.instruction.minimum` | 0.72 |
| `spring-boot-starter-openfeature-configdirector/pom.xml` | `jacoco.instruction.minimum` | 1.00 |
| `spring-boot-starter-openfeature-datadog/pom.xml` | `jacoco.instruction.minimum` | 1.00 |
| `spring-boot-starter-openfeature-devcycle/pom.xml` | `jacoco.instruction.minimum` | 1.00 |
| `spring-boot-starter-openfeature-envvar/pom.xml` | `jacoco.instruction.minimum` | 1.00 |
| `spring-boot-starter-openfeature-featbit/pom.xml` | `jacoco.instruction.minimum` | 1.00 |
| `spring-boot-starter-openfeature-featureflip/pom.xml` | `jacoco.instruction.minimum` | 1.00 |
| `spring-boot-starter-openfeature-flagd/pom.xml` | `jacoco.instruction.minimum` | 0.89 |
| `spring-boot-starter-openfeature-flagsmith/pom.xml` | `jacoco.instruction.minimum` | 1.00 |
| `spring-boot-starter-openfeature-flipt/pom.xml` | `jacoco.instruction.minimum` | 1.00 |
| `spring-boot-starter-openfeature-gcp/pom.xml` | `jacoco.instruction.minimum` | 1.00 |
| `spring-boot-starter-openfeature-gofeatureflag/pom.xml` | `jacoco.instruction.minimum` | 0.91 |
| `spring-boot-starter-openfeature-growthbook/pom.xml` | `jacoco.instruction.minimum` | 0.94 |
| `spring-boot-starter-openfeature-jsonlogic/pom.xml` | `jacoco.instruction.minimum` | 0.94 |
| `spring-boot-starter-openfeature-kameleoon/pom.xml` | `jacoco.instruction.minimum` | 1.00 |
| `spring-boot-starter-openfeature-launchdarkly/pom.xml` | `jacoco.instruction.minimum` | 1.00 |
| `spring-boot-starter-openfeature-mixpanel/pom.xml` | `jacoco.instruction.minimum` | 1.00 |
| `spring-boot-starter-openfeature-multiprovider/pom.xml` | `jacoco.instruction.minimum` | 0.87 |
| `spring-boot-starter-openfeature-octopusdeploy/pom.xml` | `jacoco.instruction.minimum` | 1.00 |
| `spring-boot-starter-openfeature-ofrep/pom.xml` | `jacoco.instruction.minimum` | 1.0 |
| `spring-boot-starter-openfeature-optimizely/pom.xml` | `jacoco.instruction.minimum` | 1.0 |
| `spring-boot-starter-openfeature-split/pom.xml` | `jacoco.instruction.minimum` | 1.00 |
| `spring-boot-starter-openfeature-statsig/pom.xml` | `jacoco.instruction.minimum` | 1.00 |
| `spring-boot-starter-openfeature-superposition/pom.xml` | `jacoco.instruction.minimum` | 1.00 |
| `spring-boot-starter-openfeature-unleash/pom.xml` | `jacoco.instruction.minimum` | 0.90 |
| `spring-boot-starter-openfeature-vwo/pom.xml` | `jacoco.instruction.minimum` | 1.00 |
| `spring-openfeature/pom.xml` | `jacoco.instruction.minimum` | 1.00 |

## 3. Parents and imported BOMs

| Kind | Declared in | Coordinate | pinned | release (repo) | latest plain | verdict |
| --- | --- | --- | --- | --- | --- | --- |
| bom import | `pom.xml` | `com.squareup.okhttp3:okhttp-bom` | `5.5.1` | `5.5.1` | `5.5.1` | current |
| parent | `spring-boot-starter-openfeature-statsig/pom.xml` | `org.iromu.openfeature:spring-boot-openfeature` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| bom import | `spring-boot-starter-openfeature-statsig/pom.xml` | `org.springframework.boot:spring-boot-dependencies` | `4.2.1` | `4.2.1` | `4.2.1` | current |
| bom import | `spring-boot-starter-openfeature-statsig/pom.xml` | `org.iromu.openfeature:spring-boot-openfeature-dependencies` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| parent | `spring-boot-starter-openfeature-optimizely/pom.xml` | `org.iromu.openfeature:spring-boot-openfeature` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| bom import | `spring-boot-starter-openfeature-optimizely/pom.xml` | `org.springframework.boot:spring-boot-dependencies` | `4.2.1` | `4.2.1` | `4.2.1` | current |
| bom import | `spring-boot-starter-openfeature-optimizely/pom.xml` | `org.iromu.openfeature:spring-boot-openfeature-dependencies` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| parent | `examples/pom.xml` | `org.springframework.boot:spring-boot-starter-parent` | `4.2.1` | `4.2.1` | `4.2.1` | current |
| parent | `examples/ageris-simple/pom.xml` | `org.iromu.openfeature.examples:examples` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| parent | `examples/configcat-simple/pom.xml` | `org.iromu.openfeature.examples:examples` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| parent | `examples/growthbook-simple/pom.xml` | `org.iromu.openfeature.examples:examples` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| parent | `examples/multiprovider-simple/pom.xml` | `org.iromu.openfeature.examples:examples` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| parent | `examples/datadog-simple/pom.xml` | `org.iromu.openfeature.examples:examples` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| parent | `examples/gofeatureflag-simple/pom.xml` | `org.iromu.openfeature.examples:examples` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| parent | `examples/octopusdeploy-simple/pom.xml` | `org.iromu.openfeature.examples:examples` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| parent | `examples/flagsmith-simple/pom.xml` | `org.iromu.openfeature.examples:examples` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| parent | `examples/optimizely-simple/pom.xml` | `org.iromu.openfeature.examples:examples` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| parent | `examples/unleash-simple/pom.xml` | `org.iromu.openfeature.examples:examples` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| parent | `examples/launchdarkly-simple/pom.xml` | `org.iromu.openfeature.examples:examples` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| parent | `examples/mixpanel-simple/pom.xml` | `org.iromu.openfeature.examples:examples` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| parent | `examples/confidence-simple/pom.xml` | `org.iromu.openfeature.examples:examples` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| parent | `examples/flipt-simple/pom.xml` | `org.iromu.openfeature.examples:examples` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| parent | `examples/flagd-simple/pom.xml` | `org.iromu.openfeature.examples:examples` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| parent | `examples/jsonlogic-simple/pom.xml` | `org.iromu.openfeature.examples:examples` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| parent | `examples/superposition-simple/pom.xml` | `org.iromu.openfeature.examples:examples` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| parent | `examples/featbit-simple/pom.xml` | `org.iromu.openfeature.examples:examples` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| parent | `examples/vwo-simple/pom.xml` | `org.iromu.openfeature.examples:examples` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| parent | `examples/configdirector-simple/pom.xml` | `org.iromu.openfeature.examples:examples` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| parent | `examples/envvar-simple/pom.xml` | `org.iromu.openfeature.examples:examples` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| parent | `examples/cloudbees-simple/pom.xml` | `org.iromu.openfeature.examples:examples` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| parent | `examples/unleash-advanced/pom.xml` | `org.iromu.openfeature.examples:examples` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| parent | `examples/split-simple/pom.xml` | `org.iromu.openfeature.examples:examples` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| parent | `examples/devcycle-simple/pom.xml` | `org.iromu.openfeature.examples:examples` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| parent | `examples/gcp-simple/pom.xml` | `org.iromu.openfeature.examples:examples` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| parent | `examples/kameleoon-simple/pom.xml` | `org.iromu.openfeature.examples:examples` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| parent | `examples/statsig-simple/pom.xml` | `org.iromu.openfeature.examples:examples` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| parent | `examples/ofrep-simple/pom.xml` | `org.iromu.openfeature.examples:examples` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| parent | `examples/featureflip-simple/pom.xml` | `org.iromu.openfeature.examples:examples` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| parent | `spring-boot-openfeature-autoconfigure/pom.xml` | `org.iromu.openfeature:spring-boot-openfeature` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| bom import | `spring-boot-openfeature-autoconfigure/pom.xml` | `org.springframework.boot:spring-boot-dependencies` | `4.2.1` | `4.2.1` | `4.2.1` | current |
| parent | `spring-boot-starter-openfeature-vwo/pom.xml` | `org.iromu.openfeature:spring-boot-openfeature` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| bom import | `spring-boot-starter-openfeature-vwo/pom.xml` | `org.springframework.boot:spring-boot-dependencies` | `4.2.1` | `4.2.1` | `4.2.1` | current |
| bom import | `spring-boot-starter-openfeature-vwo/pom.xml` | `org.iromu.openfeature:spring-boot-openfeature-dependencies` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| parent | `spring-boot-starter-openfeature-confidence/pom.xml` | `org.iromu.openfeature:spring-boot-openfeature` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| bom import | `spring-boot-starter-openfeature-confidence/pom.xml` | `org.springframework.boot:spring-boot-dependencies` | `4.2.1` | `4.2.1` | `4.2.1` | current |
| bom import | `spring-boot-starter-openfeature-confidence/pom.xml` | `org.iromu.openfeature:spring-boot-openfeature-dependencies` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| parent | `spring-boot-starter-openfeature-gofeatureflag/pom.xml` | `org.iromu.openfeature:spring-boot-openfeature` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| bom import | `spring-boot-starter-openfeature-gofeatureflag/pom.xml` | `org.springframework.boot:spring-boot-dependencies` | `4.2.1` | `4.2.1` | `4.2.1` | current |
| bom import | `spring-boot-starter-openfeature-gofeatureflag/pom.xml` | `org.iromu.openfeature:spring-boot-openfeature-dependencies` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| parent | `spring-boot-starter-openfeature-flagsmith/pom.xml` | `org.iromu.openfeature:spring-boot-openfeature` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| bom import | `spring-boot-starter-openfeature-flagsmith/pom.xml` | `org.springframework.boot:spring-boot-dependencies` | `4.2.1` | `4.2.1` | `4.2.1` | current |
| bom import | `spring-boot-starter-openfeature-flagsmith/pom.xml` | `org.iromu.openfeature:spring-boot-openfeature-dependencies` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| parent | `spring-boot-starter-openfeature-jsonlogic/pom.xml` | `org.iromu.openfeature:spring-boot-openfeature` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| bom import | `spring-boot-starter-openfeature-jsonlogic/pom.xml` | `org.springframework.boot:spring-boot-dependencies` | `4.2.1` | `4.2.1` | `4.2.1` | current |
| bom import | `spring-boot-starter-openfeature-jsonlogic/pom.xml` | `org.iromu.openfeature:spring-boot-openfeature-dependencies` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| parent | `spring-boot-starter-openfeature-kameleoon/pom.xml` | `org.iromu.openfeature:spring-boot-openfeature` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| bom import | `spring-boot-starter-openfeature-kameleoon/pom.xml` | `org.springframework.boot:spring-boot-dependencies` | `4.2.1` | `4.2.1` | `4.2.1` | current |
| bom import | `spring-boot-starter-openfeature-kameleoon/pom.xml` | `org.iromu.openfeature:spring-boot-openfeature-dependencies` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| parent | `spring-boot-starter-openfeature/pom.xml` | `org.iromu.openfeature:spring-boot-openfeature` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| bom import | `spring-boot-starter-openfeature/pom.xml` | `org.iromu.openfeature:spring-boot-openfeature-dependencies` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| parent | `spring-boot-starter-openfeature-split/pom.xml` | `org.iromu.openfeature:spring-boot-openfeature` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| bom import | `spring-boot-starter-openfeature-split/pom.xml` | `org.springframework.boot:spring-boot-dependencies` | `4.2.1` | `4.2.1` | `4.2.1` | current |
| bom import | `spring-boot-starter-openfeature-split/pom.xml` | `org.iromu.openfeature:spring-boot-openfeature-dependencies` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| parent | `spring-boot-starter-openfeature-launchdarkly/pom.xml` | `org.iromu.openfeature:spring-boot-openfeature` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| bom import | `spring-boot-starter-openfeature-launchdarkly/pom.xml` | `org.springframework.boot:spring-boot-dependencies` | `4.2.1` | `4.2.1` | `4.2.1` | current |
| bom import | `spring-boot-starter-openfeature-launchdarkly/pom.xml` | `org.iromu.openfeature:spring-boot-openfeature-dependencies` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| parent | `spring-boot-starter-openfeature-configcat/pom.xml` | `org.iromu.openfeature:spring-boot-openfeature` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| bom import | `spring-boot-starter-openfeature-configcat/pom.xml` | `org.springframework.boot:spring-boot-dependencies` | `4.2.1` | `4.2.1` | `4.2.1` | current |
| bom import | `spring-boot-starter-openfeature-configcat/pom.xml` | `org.iromu.openfeature:spring-boot-openfeature-dependencies` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| parent | `spring-boot-starter-openfeature-multiprovider/pom.xml` | `org.iromu.openfeature:spring-boot-openfeature` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| bom import | `spring-boot-starter-openfeature-multiprovider/pom.xml` | `org.springframework.boot:spring-boot-dependencies` | `4.2.1` | `4.2.1` | `4.2.1` | current |
| bom import | `spring-boot-starter-openfeature-multiprovider/pom.xml` | `org.iromu.openfeature:spring-boot-openfeature-dependencies` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| parent | `spring-boot-starter-openfeature-gcp/pom.xml` | `org.iromu.openfeature:spring-boot-openfeature` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| bom import | `spring-boot-starter-openfeature-gcp/pom.xml` | `org.springframework.boot:spring-boot-dependencies` | `4.2.1` | `4.2.1` | `4.2.1` | current |
| bom import | `spring-boot-starter-openfeature-gcp/pom.xml` | `org.iromu.openfeature:spring-boot-openfeature-dependencies` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| parent | `spring-boot-starter-openfeature-flipt/pom.xml` | `org.iromu.openfeature:spring-boot-openfeature` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| bom import | `spring-boot-starter-openfeature-flipt/pom.xml` | `org.springframework.boot:spring-boot-dependencies` | `4.2.1` | `4.2.1` | `4.2.1` | current |
| bom import | `spring-boot-starter-openfeature-flipt/pom.xml` | `org.iromu.openfeature:spring-boot-openfeature-dependencies` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| parent | `spring-boot-openfeature-dependencies/pom.xml` | `org.iromu.openfeature:spring-boot-openfeature` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| parent | `spring-boot-starter-openfeature-configdirector/pom.xml` | `org.iromu.openfeature:spring-boot-openfeature` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| bom import | `spring-boot-starter-openfeature-configdirector/pom.xml` | `org.springframework.boot:spring-boot-dependencies` | `4.2.1` | `4.2.1` | `4.2.1` | current |
| bom import | `spring-boot-starter-openfeature-configdirector/pom.xml` | `org.iromu.openfeature:spring-boot-openfeature-dependencies` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| parent | `spring-boot-starter-openfeature-superposition/pom.xml` | `org.iromu.openfeature:spring-boot-openfeature` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| bom import | `spring-boot-starter-openfeature-superposition/pom.xml` | `org.springframework.boot:spring-boot-dependencies` | `4.2.1` | `4.2.1` | `4.2.1` | current |
| bom import | `spring-boot-starter-openfeature-superposition/pom.xml` | `org.iromu.openfeature:spring-boot-openfeature-dependencies` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| parent | `spring-openfeature/pom.xml` | `org.iromu.openfeature:spring-boot-openfeature` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| bom import | `spring-openfeature/pom.xml` | `org.springframework.boot:spring-boot-dependencies` | `4.2.1` | `4.2.1` | `4.2.1` | current |
| parent | `spring-boot-starter-openfeature-envvar/pom.xml` | `org.iromu.openfeature:spring-boot-openfeature` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| bom import | `spring-boot-starter-openfeature-envvar/pom.xml` | `org.springframework.boot:spring-boot-dependencies` | `4.2.1` | `4.2.1` | `4.2.1` | current |
| bom import | `spring-boot-starter-openfeature-envvar/pom.xml` | `org.iromu.openfeature:spring-boot-openfeature-dependencies` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| parent | `aggregate-report/pom.xml` | `org.iromu.openfeature:spring-boot-openfeature` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| parent | `spring-boot-starter-openfeature-octopusdeploy/pom.xml` | `org.iromu.openfeature:spring-boot-openfeature` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| bom import | `spring-boot-starter-openfeature-octopusdeploy/pom.xml` | `org.springframework.boot:spring-boot-dependencies` | `4.2.1` | `4.2.1` | `4.2.1` | current |
| bom import | `spring-boot-starter-openfeature-octopusdeploy/pom.xml` | `org.iromu.openfeature:spring-boot-openfeature-dependencies` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| parent | `spring-boot-starter-openfeature-mixpanel/pom.xml` | `org.iromu.openfeature:spring-boot-openfeature` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| bom import | `spring-boot-starter-openfeature-mixpanel/pom.xml` | `org.springframework.boot:spring-boot-dependencies` | `4.2.1` | `4.2.1` | `4.2.1` | current |
| bom import | `spring-boot-starter-openfeature-mixpanel/pom.xml` | `org.iromu.openfeature:spring-boot-openfeature-dependencies` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| parent | `spring-boot-starter-openfeature-featbit/pom.xml` | `org.iromu.openfeature:spring-boot-openfeature` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| bom import | `spring-boot-starter-openfeature-featbit/pom.xml` | `org.springframework.boot:spring-boot-dependencies` | `4.2.1` | `4.2.1` | `4.2.1` | current |
| bom import | `spring-boot-starter-openfeature-featbit/pom.xml` | `org.iromu.openfeature:spring-boot-openfeature-dependencies` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| parent | `spring-boot-starter-openfeature-datadog/pom.xml` | `org.iromu.openfeature:spring-boot-openfeature` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| bom import | `spring-boot-starter-openfeature-datadog/pom.xml` | `org.springframework.boot:spring-boot-dependencies` | `4.2.1` | `4.2.1` | `4.2.1` | current |
| bom import | `spring-boot-starter-openfeature-datadog/pom.xml` | `org.iromu.openfeature:spring-boot-openfeature-dependencies` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| parent | `spring-boot-starter-openfeature-cloudbees/pom.xml` | `org.iromu.openfeature:spring-boot-openfeature` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| bom import | `spring-boot-starter-openfeature-cloudbees/pom.xml` | `org.springframework.boot:spring-boot-dependencies` | `4.2.1` | `4.2.1` | `4.2.1` | current |
| bom import | `spring-boot-starter-openfeature-cloudbees/pom.xml` | `org.iromu.openfeature:spring-boot-openfeature-dependencies` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| parent | `spring-boot-starter-openfeature-growthbook/pom.xml` | `org.iromu.openfeature:spring-boot-openfeature` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| bom import | `spring-boot-starter-openfeature-growthbook/pom.xml` | `org.springframework.boot:spring-boot-dependencies` | `4.2.1` | `4.2.1` | `4.2.1` | current |
| bom import | `spring-boot-starter-openfeature-growthbook/pom.xml` | `org.iromu.openfeature:spring-boot-openfeature-dependencies` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| parent | `spring-boot-starter-openfeature-flagd/pom.xml` | `org.iromu.openfeature:spring-boot-openfeature` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| bom import | `spring-boot-starter-openfeature-flagd/pom.xml` | `org.springframework.boot:spring-boot-dependencies` | `4.2.1` | `4.2.1` | `4.2.1` | current |
| bom import | `spring-boot-starter-openfeature-flagd/pom.xml` | `org.iromu.openfeature:spring-boot-openfeature-dependencies` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| parent | `spring-boot-starter-openfeature-ofrep/pom.xml` | `org.iromu.openfeature:spring-boot-openfeature` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| bom import | `spring-boot-starter-openfeature-ofrep/pom.xml` | `org.springframework.boot:spring-boot-dependencies` | `4.2.1` | `4.2.1` | `4.2.1` | current |
| bom import | `spring-boot-starter-openfeature-ofrep/pom.xml` | `org.iromu.openfeature:spring-boot-openfeature-dependencies` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| parent | `spring-boot-starter-openfeature-unleash/pom.xml` | `org.iromu.openfeature:spring-boot-openfeature` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| bom import | `spring-boot-starter-openfeature-unleash/pom.xml` | `org.springframework.boot:spring-boot-dependencies` | `4.2.1` | `4.2.1` | `4.2.1` | current |
| bom import | `spring-boot-starter-openfeature-unleash/pom.xml` | `org.iromu.openfeature:spring-boot-openfeature-dependencies` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| parent | `spring-boot-starter-openfeature-ageris/pom.xml` | `org.iromu.openfeature:spring-boot-openfeature` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| bom import | `spring-boot-starter-openfeature-ageris/pom.xml` | `org.springframework.boot:spring-boot-dependencies` | `4.2.1` | `4.2.1` | `4.2.1` | current |
| bom import | `spring-boot-starter-openfeature-ageris/pom.xml` | `org.iromu.openfeature:spring-boot-openfeature-dependencies` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| parent | `spring-boot-starter-openfeature-featureflip/pom.xml` | `org.iromu.openfeature:spring-boot-openfeature` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| bom import | `spring-boot-starter-openfeature-featureflip/pom.xml` | `org.springframework.boot:spring-boot-dependencies` | `4.2.1` | `4.2.1` | `4.2.1` | current |
| bom import | `spring-boot-starter-openfeature-featureflip/pom.xml` | `org.iromu.openfeature:spring-boot-openfeature-dependencies` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| parent | `spring-boot-starter-openfeature-devcycle/pom.xml` | `org.iromu.openfeature:spring-boot-openfeature` | *n/a* | *n/a* | *n/a* | *reactor internal* |
| bom import | `spring-boot-starter-openfeature-devcycle/pom.xml` | `org.springframework.boot:spring-boot-dependencies` | `4.2.1` | `4.2.1` | `4.2.1` | current |
| bom import | `spring-boot-starter-openfeature-devcycle/pom.xml` | `org.iromu.openfeature:spring-boot-openfeature-dependencies` | *n/a* | *n/a* | *n/a* | *reactor internal* |

## 4. Declared project dependencies

Direct dependencies the reactor declares itself.

| Coordinate | pinned | in use | scopes | release (repo) | latest plain | latest any | verdict | repo |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `co.featbit:featbit-java-sdk` | `1.5.0` *(declared as* `${featbit-java-sdk.version}`*)* | `1.5.0` | compile | `1.6.0` | `1.6.0` | `1.6.0` | **behind** | central |
| `co.featbit:featbit-openfeature-provider-java-server` | `1.0.0` *(declared as* `${featbit-openfeature.version}`*)* | `1.0.0` | compile | `2.0.1` | `2.0.1` | `2.0.1` | **behind** | central |
| `com.cloudbees.openfeature:cloudbees-openfeature-provider` | `1.0.1` *(declared as* `${cloudbees-openfeature.version}`*)* | `1.0.1` | compile | `1.0.1` | `1.0.1` | `1.0.1` | current | central |
| `com.configdirector:configdirector-openfeature-server-provider` | `1.4.0` *(declared as* `${configdirector-openfeature.version}`*)* | `1.4.0` | compile | `1.4.0` | `1.4.0` | `1.4.0` | current | central |
| `com.datadoghq:dd-openfeature` | `1.68.2` *(declared as* `${datadog-openfeature.version}`*)* | `1.68.2` | compile | `1.70.0` | `1.70.0` | `1.70.0` | **behind** | central |
| `com.devcycle:java-server-sdk` | `2.10.1` *(declared as* `${devcycle-openfeature.version}`*)* | `2.10.1` | compile | `2.10.1` | `2.10.1` | `2.10.1` | current | central |
| `com.flagsmith:flagsmith-java-client` | `8.4.0` *(declared as* `${flagsmith-java-client.version}`*)* | `8.4.0` | compile | `8.6.0` | `8.6.0` | `8.6.0` | **behind** | central |
| `com.github.growthbook:growthbook-openfeature-provider-java` | `0.0.2` *(declared as* `${growthbook-provider.version}`*)* | `0.0.2` | compile | `0.0.2` | `0.0.2` | `0.0.2` | current | jitpack.io |
| `com.github.growthbook:growthbook-sdk-java` | `0.12.0` *(declared as* `${growthbook-sdk-java.version}`*)* | `0.12.0` | compile | `0.13.2` | `0.13.2` | `0.13.2` | **behind** | jitpack.io |
| `com.google.cloud:google-cloud-parametermanager` | `0.46.0` *(declared as* `${google-cloud-parametermanager.version}`*)* | `0.46.0` | compile | `0.50.0` | `0.50.0` | `0.50.0` | **behind** | central |
| `com.google.cloud:google-cloud-secretmanager` | `2.102.0` *(declared as* `${google-cloud-secretmanager.version}`*)* | `2.102.0` | compile | `2.106.0` | `2.106.0` | `2.106.0` | **behind** | central |
| `com.kameleoon:kameleoon-client-java` | `4.25.0` *(declared as* `${kameleoon-client-java.version}`*)* | `4.25.0` | compile | `4.28.1` | `4.28.1` | `4.28.1` | **behind** | central |
| `com.kameleoon:kameleoon-openfeature-java` | `0.0.1` *(declared as* `${kameleoon-openfeature.version}`*)* | `0.0.1` | compile | `0.0.1` | `0.0.1` | `0.0.1` | current | central |
| `com.launchdarkly:launchdarkly-java-server-sdk` | `7.17.5` *(declared as* `${launchdarkly-java-server-sdk.version}`*)* | `7.17.5` | compile | `7.20.0` | `7.20.0` | `7.20.0` | **behind** | central |
| `com.launchdarkly:launchdarkly-openfeature-serverprovider` | `2.0.0` *(declared as* `${launchdarkly-openfeature.version}`*)* | `2.0.0` | compile | `2.1.0` | `2.1.0` | `2.1.0` | **behind** | central |
| `com.mixpanel:mixpanel-java-openfeature` | `0.2.0` *(declared as* `${mixpanel-openfeature.version}`*)* | `0.2.0` | compile | `0.3.1` | `0.3.1` | `0.3.1` | **behind** | central |
| `com.octopus.openfeature:octopus-openfeature-provider` | `2.1.0` *(declared as* `${octopusdeploy-openfeature.version}`*)* | `2.1.0` | compile | `2.1.0` | `2.1.0` | `2.1.0` | current | central |
| `com.optimizely.ab:core-api` | `4.7.0` *(declared as* `${optimizely-sdk.version}`*)* | `4.7.0` | compile | `4.7.0` | `4.7.0` | `4.7.0` | current | central |
| `com.optimizely.ab:core-httpclient-impl` | `4.7.0` *(declared as* `${optimizely-sdk.version}`*)* | `4.7.0` | compile | `4.7.0` | `4.7.0` | `4.7.0` | current | central |
| `com.spotify.confidence:openfeature-provider` | `0.7.0` *(declared as* `${confidence-openfeature.version}`*)* | `0.7.0` | compile | `0.7.0` | `0.7.0` | `0.7.0` | current | central |
| `com.squareup.okhttp3:mockwebserver` | `5.5.1` | `5.5.1` | test | `5.5.1` | `5.5.1` | `5.5.1` | current | central |
| `com.squareup.okhttp3:okhttp` | *by BOM* | `5.5.1` | compile, runtime | `5.5.1` | `5.5.1` | `5.5.1` | current | central |
| `com.squareup.okhttp3:okhttp-bom` | `5.5.1` *(declared as* `${okhttp.version}`*)* | *not resolved* | import | `5.5.1` | `5.5.1` | `5.5.1` | current | central |
| `com.squareup.okhttp3:okhttp-jvm` | *by BOM* | `5.5.1` | compile, runtime, test | `5.5.1` | `5.5.1` | `5.5.1` | current | central |
| `com.vwo.sdk:vwo-fme-java-sdk` | `1.65.0` *(declared as* `${vwo-fme-java-sdk.version}`*)* | `1.65.0` | compile | `1.85.0` | `1.85.0` | `1.85.0` | **behind** | central |
| `com.vwo.sdk:vwo-openfeature-provider-java` | `1.0.0` *(declared as* `${vwo-openfeature.version}`*)* | `1.0.0` | compile | `1.0.0` | `1.0.0` | `1.0.0` | current | central |
| `dev.openfeature:sdk` | `1.23.0` *(declared as* `${sdk.version}`*)* | `1.23.0` | compile | `1.23.0` | `1.23.0` | `1.23.0` | current | central |
| `dev.openfeature.contrib.providers:configcat` | `0.2.1` *(declared as* `${configcat.version}`*)* | `0.2.1` | compile | `0.2.1` | `0.2.1` | `0.2.1` | current | central |
| `dev.openfeature.contrib.providers:env-var` | `0.0.12` *(declared as* `${env-var.version}`*)* | `0.0.12` | compile, test | `0.0.12` | `0.0.12` | `0.0.12` | current | central |
| `dev.openfeature.contrib.providers:flagd` | `0.15.0` *(declared as* `${flagd.version}`*)* | `0.15.0` | compile | `0.15.1` | `0.15.1` | `0.15.1` | **behind** | central |
| `dev.openfeature.contrib.providers:flagsmith` | `0.0.13` *(declared as* `${flagsmith.version}`*)* | `0.0.13` | compile | `0.0.13` | `0.0.13` | `0.0.13` | current | central |
| `dev.openfeature.contrib.providers:flipt` | `0.1.4` *(declared as* `${flipt.version}`*)* | `0.1.4` | compile | `0.1.4` | `0.1.4` | `0.1.4` | current | central |
| `dev.openfeature.contrib.providers:gcp` | `0.0.2` *(declared as* `${gcp.version}`*)* | `0.0.2` | compile | `0.0.2` | `0.0.2` | `0.0.2` | current | central |
| `dev.openfeature.contrib.providers:go-feature-flag` | `2.0.2` *(declared as* `${go-feature-flag.version}`*)* | `2.0.2` | compile | `2.3.0` | `2.3.0` | `2.3.0` | **behind** | central |
| `dev.openfeature.contrib.providers:jsonlogic-eval-provider` | `1.3.0` *(declared as* `${jsonlogic-eval-provider.version}`*)* | `1.3.0` | compile | `1.3.0` | `1.3.0` | `1.3.0` | current | central |
| `dev.openfeature.contrib.providers:multiprovider` | `0.0.3` *(declared as* `${multiprovider.version}`*)* | `0.0.3` | compile | `0.0.3` | `0.0.3` | `0.0.3` | current | central |
| `dev.openfeature.contrib.providers:ofrep` | `0.0.2` *(declared as* `${ofrep.version}`*)* | `0.0.2` | compile | `0.0.2` | `0.0.2` | `0.0.2` | current | central |
| `dev.openfeature.contrib.providers:optimizely` | `1.0.0` *(declared as* `${optimizely.version}`*)* | `1.0.0` | compile | `1.0.0` | `1.0.0` | `1.0.0` | current | central |
| `dev.openfeature.contrib.providers:statsig` | `0.2.1` *(declared as* `${statsig.version}`*)* | `0.2.1` | compile | `0.2.1` | `0.2.1` | `0.2.1` | current | central |
| `dev.openfeature.contrib.providers:unleash` | `0.1.3-alpha` *(declared as* `${unleash.version}`*)* | `0.1.3-alpha` | compile | `0.1.3-alpha` | *n/a* | `0.1.3-alpha` | current | central |
| `io.featureflip:featureflip-openfeature` | `0.2.2` *(declared as* `${featureflip-openfeature.version}`*)* | `0.2.2` | compile | `0.2.3` | `0.2.3` | `0.2.3` | **behind** | central |
| `io.getunleash:unleash-client-java` | `12.3.2` *(declared as* `${unleash-client-java.version}`*)* | `12.3.2` | compile | `12.3.3` | `12.3.3` | `12.3.3` | **behind** | central |
| `io.github.lichtsinn:ageris-openfeature` | `0.7.0` *(declared as* `${ageris-openfeature.version}`*)* | `0.7.0` | compile | `0.7.0` | `0.7.0` | `0.7.0` | current | central |
| `io.juspay.superposition:openfeature-provider` | `0.118.2` *(declared as* `${superposition-openfeature.version}`*)* | `0.118.2` | compile | `0.122.0` | `0.122.0` | `0.122.0` | **behind** | central |
| `io.split.client:java-client` | `4.19.1` *(declared as* `${split-java-client.version}`*)* | `4.19.1` | compile | `4.19.1` | `4.19.1` | `4.19.1` | current | central |
| `io.split.openfeature:split-openfeature-provider` | `1.2.2` *(declared as* `${split-openfeature.version}`*)* | `1.2.2` | compile | `1.3.0` | `1.3.0` | `1.3.0` | **behind** | central |
| `org.json:json` | `20260814` *(declared as* `${json.version}`*)* | `20250517`, `20260814` | compile | `20261213` | `20261213` | `20261213` | **behind** | central |
| `org.projectlombok:lombok` | *by BOM* | `1.18.48` | provided | `1.18.48` | `1.18.48` | `1.18.48` | current | central |
| `org.slf4j:slf4j-api` | *by BOM* | `2.0.20` | compile | `2.1.0-alpha1` | `2.0.20` | `2.1.0-alpha1` | current | central |
| `org.springdoc:springdoc-openapi-starter-webflux-ui` | `3.2.0` *(declared as* `${sprindoc-openapi.version}`*)* | *not resolved* | compile | `3.3.1` | `3.3.1` | `3.3.1` | **behind** | central |
| `org.springframework.boot:spring-boot-autoconfigure` | *by BOM* | `4.2.1` | compile | `4.2.1` | `4.2.1` | `4.2.1` | current | central |
| `org.springframework.boot:spring-boot-autoconfigure-processor` | *by BOM* | `4.2.1` | compile | `4.2.1` | `4.2.1` | `4.2.1` | current | central |
| `org.springframework.boot:spring-boot-configuration-processor` | *by BOM* | `4.2.1` | compile | `4.2.1` | `4.2.1` | `4.2.1` | current | central |
| `org.springframework.boot:spring-boot-dependencies` | `4.2.1` *(declared as* `${spring-boot.version}`*)* | *not resolved* | import | `4.2.1` | `4.2.1` | `4.2.1` | current | central |
| `org.springframework.boot:spring-boot-starter-actuator` | *by BOM* | `4.2.1` | compile | `4.2.1` | `4.2.1` | `4.2.1` | current | central |
| `org.springframework.boot:spring-boot-starter-aspectj` | *by BOM* | `4.2.1` | compile | `4.2.1` | `4.2.1` | `4.2.1` | current | central |
| `org.springframework.boot:spring-boot-starter-security` | *by BOM* | `4.2.1` | compile | `4.2.1` | `4.2.1` | `4.2.1` | current | central |
| `org.springframework.boot:spring-boot-starter-test` | *by BOM* | `4.2.1` | test | `4.2.1` | `4.2.1` | `4.2.1` | current | central |
| `org.springframework.boot:spring-boot-starter-webflux` | *by BOM* | *not resolved* | compile | `4.2.1` | `4.2.1` | `4.2.1` | *unpinned* | central |
| `org.springframework.security:spring-security-test` | *by BOM* | `7.2.1` | test | `7.2.1` | `7.2.1` | `7.2.1` | current | central |
| `com.puppycrawl.tools:checkstyle` *(plugin tooling)* | `12.3.1` | *not resolved* | compile | `14.6.0` | `14.6.0` | `14.6.0` | **behind** | central |
| `io.spring.javaformat:spring-javaformat-checkstyle` *(plugin tooling)* | `0.0.48` *(declared as* `${io.spring.javaformat.version}`*)* | *not resolved* | compile | `0.0.48` | `0.0.48` | `0.0.48` | current | central |

Behind the latest plain release:

- `co.featbit:featbit-java-sdk`: pinned `1.5.0`, latest plain `1.6.0`
- `co.featbit:featbit-openfeature-provider-java-server`: pinned `1.0.0`, latest plain `2.0.1`
- `com.datadoghq:dd-openfeature`: pinned `1.68.2`, latest plain `1.70.0`
- `com.flagsmith:flagsmith-java-client`: pinned `8.4.0`, latest plain `8.6.0`
- `com.github.growthbook:growthbook-sdk-java`: pinned `0.12.0`, latest plain `0.13.2`
- `com.google.cloud:google-cloud-parametermanager`: pinned `0.46.0`, latest plain `0.50.0`
- `com.google.cloud:google-cloud-secretmanager`: pinned `2.102.0`, latest plain `2.106.0`
- `com.kameleoon:kameleoon-client-java`: pinned `4.25.0`, latest plain `4.28.1`
- `com.launchdarkly:launchdarkly-java-server-sdk`: pinned `7.17.5`, latest plain `7.20.0`
- `com.launchdarkly:launchdarkly-openfeature-serverprovider`: pinned `2.0.0`, latest plain `2.1.0`
- `com.mixpanel:mixpanel-java-openfeature`: pinned `0.2.0`, latest plain `0.3.1`
- `com.vwo.sdk:vwo-fme-java-sdk`: pinned `1.65.0`, latest plain `1.85.0`
- `dev.openfeature.contrib.providers:flagd`: pinned `0.15.0`, latest plain `0.15.1`
- `dev.openfeature.contrib.providers:go-feature-flag`: pinned `2.0.2`, latest plain `2.3.0`
- `io.featureflip:featureflip-openfeature`: pinned `0.2.2`, latest plain `0.2.3`
- `io.getunleash:unleash-client-java`: pinned `12.3.2`, latest plain `12.3.3`
- `io.juspay.superposition:openfeature-provider`: pinned `0.118.2`, latest plain `0.122.0`
- `io.split.openfeature:split-openfeature-provider`: pinned `1.2.2`, latest plain `1.3.0`
- `org.json:json`: pinned `20260814`, latest plain `20261213`
- `org.springdoc:springdoc-openapi-starter-webflux-ui`: pinned `3.2.0`, latest plain `3.3.1`
- `com.puppycrawl.tools:checkstyle`: pinned `12.3.1`, latest plain `14.6.0`

### Reactor-internal coordinates

Built by this project, so no repository "latest" applies.

| Coordinate | pinned | declared in |
| --- | --- | --- |
| `org.iromu.openfeature:spring-boot-openfeature-autoconfigure` | `4.2.0-SNAPSHOT` | `spring-boot-starter-openfeature-ageris/pom.xml`, `spring-boot-starter-openfeature-cloudbees/pom.xml`, `spring-boot-starter-openfeature-confidence/pom.xml`, `spring-boot-starter-openfeature-configcat/pom.xml`, `spring-boot-starter-openfeature-configdirector/pom.xml`, `spring-boot-starter-openfeature-datadog/pom.xml`, `spring-boot-starter-openfeature-devcycle/pom.xml`, `spring-boot-starter-openfeature-envvar/pom.xml`, `spring-boot-starter-openfeature-featbit/pom.xml`, `spring-boot-starter-openfeature-featureflip/pom.xml`, `spring-boot-starter-openfeature-flagd/pom.xml`, `spring-boot-starter-openfeature-flagsmith/pom.xml`, `spring-boot-starter-openfeature-flipt/pom.xml`, `spring-boot-starter-openfeature-gcp/pom.xml`, `spring-boot-starter-openfeature-gofeatureflag/pom.xml`, `spring-boot-starter-openfeature-growthbook/pom.xml`, `spring-boot-starter-openfeature-jsonlogic/pom.xml`, `spring-boot-starter-openfeature-kameleoon/pom.xml`, `spring-boot-starter-openfeature-launchdarkly/pom.xml`, `spring-boot-starter-openfeature-mixpanel/pom.xml`, `spring-boot-starter-openfeature-multiprovider/pom.xml`, `spring-boot-starter-openfeature-octopusdeploy/pom.xml`, `spring-boot-starter-openfeature-ofrep/pom.xml`, `spring-boot-starter-openfeature-optimizely/pom.xml`, `spring-boot-starter-openfeature-split/pom.xml`, `spring-boot-starter-openfeature-statsig/pom.xml`, `spring-boot-starter-openfeature-superposition/pom.xml`, `spring-boot-starter-openfeature-unleash/pom.xml`, `spring-boot-starter-openfeature-vwo/pom.xml`, `spring-boot-starter-openfeature/pom.xml` |
| `org.iromu.openfeature:spring-boot-openfeature-dependencies` | `4.2.0-SNAPSHOT` | `spring-boot-starter-openfeature-ageris/pom.xml`, `spring-boot-starter-openfeature-cloudbees/pom.xml`, `spring-boot-starter-openfeature-confidence/pom.xml`, `spring-boot-starter-openfeature-configcat/pom.xml`, `spring-boot-starter-openfeature-configdirector/pom.xml`, `spring-boot-starter-openfeature-datadog/pom.xml`, `spring-boot-starter-openfeature-devcycle/pom.xml`, `spring-boot-starter-openfeature-envvar/pom.xml`, `spring-boot-starter-openfeature-featbit/pom.xml`, `spring-boot-starter-openfeature-featureflip/pom.xml`, `spring-boot-starter-openfeature-flagd/pom.xml`, `spring-boot-starter-openfeature-flagsmith/pom.xml`, `spring-boot-starter-openfeature-flipt/pom.xml`, `spring-boot-starter-openfeature-gcp/pom.xml`, `spring-boot-starter-openfeature-gofeatureflag/pom.xml`, `spring-boot-starter-openfeature-growthbook/pom.xml`, `spring-boot-starter-openfeature-jsonlogic/pom.xml`, `spring-boot-starter-openfeature-kameleoon/pom.xml`, `spring-boot-starter-openfeature-launchdarkly/pom.xml`, `spring-boot-starter-openfeature-mixpanel/pom.xml`, `spring-boot-starter-openfeature-multiprovider/pom.xml`, `spring-boot-starter-openfeature-octopusdeploy/pom.xml`, `spring-boot-starter-openfeature-ofrep/pom.xml`, `spring-boot-starter-openfeature-optimizely/pom.xml`, `spring-boot-starter-openfeature-split/pom.xml`, `spring-boot-starter-openfeature-statsig/pom.xml`, `spring-boot-starter-openfeature-superposition/pom.xml`, `spring-boot-starter-openfeature-unleash/pom.xml`, `spring-boot-starter-openfeature-vwo/pom.xml`, `spring-boot-starter-openfeature/pom.xml` |
| `org.iromu.openfeature:spring-boot-starter-openfeature-ageris` | `4.2.0-SNAPSHOT` | `examples/ageris-simple/pom.xml` |
| `org.iromu.openfeature:spring-boot-starter-openfeature-cloudbees` | `4.2.0-SNAPSHOT` | `examples/cloudbees-simple/pom.xml` |
| `org.iromu.openfeature:spring-boot-starter-openfeature-confidence` | `4.2.0-SNAPSHOT` | `examples/confidence-simple/pom.xml` |
| `org.iromu.openfeature:spring-boot-starter-openfeature-configcat` | `4.2.0-SNAPSHOT` | `examples/configcat-simple/pom.xml` |
| `org.iromu.openfeature:spring-boot-starter-openfeature-configdirector` | `4.2.0-SNAPSHOT` | `examples/configdirector-simple/pom.xml` |
| `org.iromu.openfeature:spring-boot-starter-openfeature-datadog` | `4.2.0-SNAPSHOT` | `examples/datadog-simple/pom.xml` |
| `org.iromu.openfeature:spring-boot-starter-openfeature-devcycle` | `4.2.0-SNAPSHOT` | `examples/devcycle-simple/pom.xml` |
| `org.iromu.openfeature:spring-boot-starter-openfeature-envvar` | `4.2.0-SNAPSHOT` | `examples/envvar-simple/pom.xml`, `examples/multiprovider-simple/pom.xml`, `spring-boot-starter-openfeature-multiprovider/pom.xml` |
| `org.iromu.openfeature:spring-boot-starter-openfeature-featbit` | `4.2.0-SNAPSHOT` | `examples/featbit-simple/pom.xml` |
| `org.iromu.openfeature:spring-boot-starter-openfeature-featureflip` | `4.2.0-SNAPSHOT` | `examples/featureflip-simple/pom.xml` |
| `org.iromu.openfeature:spring-boot-starter-openfeature-flagd` | `4.2.0-SNAPSHOT` | `examples/flagd-simple/pom.xml` |
| `org.iromu.openfeature:spring-boot-starter-openfeature-flagsmith` | `4.2.0-SNAPSHOT` | `examples/flagsmith-simple/pom.xml` |
| `org.iromu.openfeature:spring-boot-starter-openfeature-flipt` | `4.2.0-SNAPSHOT` | `examples/flipt-simple/pom.xml` |
| `org.iromu.openfeature:spring-boot-starter-openfeature-gcp` | `4.2.0-SNAPSHOT` | `examples/gcp-simple/pom.xml` |
| `org.iromu.openfeature:spring-boot-starter-openfeature-gofeatureflag` | `4.2.0-SNAPSHOT` | `examples/gofeatureflag-simple/pom.xml` |
| `org.iromu.openfeature:spring-boot-starter-openfeature-growthbook` | `4.2.0-SNAPSHOT` | `examples/growthbook-simple/pom.xml` |
| `org.iromu.openfeature:spring-boot-starter-openfeature-jsonlogic` | `4.2.0-SNAPSHOT` | `examples/jsonlogic-simple/pom.xml` |
| `org.iromu.openfeature:spring-boot-starter-openfeature-kameleoon` | `4.2.0-SNAPSHOT` | `examples/kameleoon-simple/pom.xml` |
| `org.iromu.openfeature:spring-boot-starter-openfeature-launchdarkly` | `4.2.0-SNAPSHOT` | `examples/launchdarkly-simple/pom.xml` |
| `org.iromu.openfeature:spring-boot-starter-openfeature-mixpanel` | `4.2.0-SNAPSHOT` | `examples/mixpanel-simple/pom.xml` |
| `org.iromu.openfeature:spring-boot-starter-openfeature-multiprovider` | `4.2.0-SNAPSHOT` | `examples/multiprovider-simple/pom.xml` |
| `org.iromu.openfeature:spring-boot-starter-openfeature-octopusdeploy` | `4.2.0-SNAPSHOT` | `examples/octopusdeploy-simple/pom.xml` |
| `org.iromu.openfeature:spring-boot-starter-openfeature-ofrep` | `4.2.0-SNAPSHOT` | `examples/ofrep-simple/pom.xml` |
| `org.iromu.openfeature:spring-boot-starter-openfeature-optimizely` | `4.2.0-SNAPSHOT` | `examples/optimizely-simple/pom.xml` |
| `org.iromu.openfeature:spring-boot-starter-openfeature-split` | `4.2.0-SNAPSHOT` | `examples/split-simple/pom.xml` |
| `org.iromu.openfeature:spring-boot-starter-openfeature-statsig` | `4.2.0-SNAPSHOT` | `examples/statsig-simple/pom.xml` |
| `org.iromu.openfeature:spring-boot-starter-openfeature-superposition` | `4.2.0-SNAPSHOT` | `examples/superposition-simple/pom.xml` |
| `org.iromu.openfeature:spring-boot-starter-openfeature-unleash` | `4.2.0-SNAPSHOT` | `examples/unleash-advanced/pom.xml`, `examples/unleash-simple/pom.xml` |
| `org.iromu.openfeature:spring-boot-starter-openfeature-vwo` | `4.2.0-SNAPSHOT` | `examples/vwo-simple/pom.xml` |
| `org.iromu.openfeature:spring-openfeature` | `4.2.0-SNAPSHOT` | `spring-boot-openfeature-autoconfigure/pom.xml` |

## Appendix A - full resolved dependency closure

Every external coordinate appearing in the resolved closure of the reactor:
**290** coordinates, of which **147** sit behind the latest plain release.

| Coordinate | in use | scopes | release (repo) | latest plain | latest any | verdict | repo |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `ch.qos.logback:logback-classic` | `1.6.8` | compile | `1.6.10` | `1.6.10` | `1.6.10` | **behind** | central |
| `ch.qos.logback:logback-core` | `1.6.8` | compile | `1.6.10` | `1.6.10` | `1.6.10` | **behind** | central |
| `co.featbit:featbit-java-sdk` | `1.5.0` | compile | `1.6.0` | `1.6.0` | `1.6.0` | **behind** | central |
| `co.featbit:featbit-openfeature-provider-java-server` | `1.0.0` | compile | `2.0.1` | `2.0.1` | `2.0.1` | **behind** | central |
| `com.alibaba:transmittable-thread-local` | `2.12.6` | compile | `2.14.5` | `2.14.5` | `2.14.5` | **behind** | central |
| `com.cloudbees.openfeature:cloudbees-openfeature-provider` | `1.0.1` | compile | `1.0.1` | `1.0.1` | `1.0.1` | current | central |
| `com.configcat:configcat-java-client` | `9.4.3` | compile | `10.1.0` | `10.1.0` | `10.1.0` | **behind** | central |
| `com.configdirector:configdirector-openfeature-server-provider` | `1.4.0` | compile | `1.4.0` | `1.4.0` | `1.4.0` | current | central |
| `com.configdirector:configdirector-server-sdk` | `1.7.0` | compile | `1.7.0` | `1.7.0` | `1.7.0` | current | central |
| `com.datadoghq:dd-openfeature` | `1.68.2` | compile | `1.70.0` | `1.70.0` | `1.70.0` | **behind** | central |
| `com.devcycle:java-server-sdk` | `2.10.1` | compile | `2.10.1` | `2.10.1` | `2.10.1` | current | central |
| `com.dylibso.chicory:log` | `1.7.5` | compile | `1.7.5` | `1.7.5` | `1.7.5` | current | central |
| `com.dylibso.chicory:runtime` | `1.7.5` | compile | `1.7.5` | `1.7.5` | `1.7.5` | current | central |
| `com.dylibso.chicory:wasi` | `1.7.5` | compile | `1.7.5` | `1.7.5` | `1.7.5` | current | central |
| `com.dylibso.chicory:wasm` | `1.7.5` | compile | `1.7.5` | `1.7.5` | `1.7.5` | current | central |
| `com.ethlo.time:itu` | `1.14.0` | compile | `1.17.0` | `1.17.0` | `1.17.0` | **behind** | central |
| `com.fasterxml.jackson.core:jackson-annotations` | `2.21` | compile, runtime | `3.0-rc5` | `2.23` | `3.0-rc5` | **behind** | central |
| `com.fasterxml.jackson.core:jackson-core` | `2.21.9` | compile, runtime | `2.23.1` | `2.23.1` | `2.23.1` | **behind** | central |
| `com.fasterxml.jackson.core:jackson-databind` | `2.21.9` | compile, runtime | `2.23.1` | `2.23.1` | `2.23.1` | **behind** | central |
| `com.fasterxml.jackson.dataformat:jackson-dataformat-yaml` | `2.21.9` | compile | `2.23.1` | `2.23.1` | `2.23.1` | **behind** | central |
| `com.fasterxml.jackson.datatype:jackson-datatype-jdk8` | `2.21.9` | compile | `2.23.1` | `2.23.1` | `2.23.1` | **behind** | central |
| `com.fasterxml.jackson.datatype:jackson-datatype-jsr310` | `2.21.9` | compile, runtime | `2.23.1` | `2.23.1` | `2.23.1` | **behind** | central |
| `com.flagsmith:flagsmith-java-client` | `8.4.0` | compile | `8.6.0` | `8.6.0` | `8.6.0` | **behind** | central |
| `com.github.ben-manes.caffeine:caffeine` | `3.3.1` | compile, runtime | `3.3.1` | `3.3.1` | `3.3.1` | current | central |
| `com.github.eprst:murmur3` | `0.4.3` | compile | `0.4.3` | `0.4.3` | `0.4.3` | current | central |
| `com.github.growthbook:growthbook-openfeature-provider-java` | `0.0.2` | compile | `0.0.2` | `0.0.2` | `0.0.2` | current | jitpack.io |
| `com.github.growthbook:growthbook-sdk-java` | `0.12.0` | compile | `0.13.2` | `0.13.2` | `0.13.2` | **behind** | jitpack.io |
| `com.github.growthbook.growthbook-sdk-java:growthbook-cache-caffeine` | `0.12.0` | compile | `0.13.2` | `0.13.2` | `0.13.2` | **behind** | jitpack.io |
| `com.github.growthbook.growthbook-sdk-java:growthbook-cache-jcache` | `0.12.0` | compile | `0.13.2` | `0.13.2` | `0.13.2` | **behind** | jitpack.io |
| `com.github.growthbook.growthbook-sdk-java:growthbook-cache-redis` | `0.12.0` | compile | `0.13.2` | `0.13.2` | `0.13.2` | **behind** | jitpack.io |
| `com.github.growthbook.growthbook-sdk-java:lib` | `0.12.0` | compile | `0.13.2` | `0.13.2` | `0.13.2` | **behind** | jitpack.io |
| `com.github.spotbugs:spotbugs-annotations` | `4.9.8` | compile | `4.10.5` | `4.10.5` | `4.10.5` | **behind** | central |
| `com.github.ua-parser:uap-java` | `1.6.1` | runtime | `1.6.1` | `1.6.1` | `1.6.1` | current | central |
| `com.google.android:annotations` | `4.1.1.4` | runtime | `4.1.1.4` | `4.1.1.4` | `4.1.1.4` | current | central |
| `com.google.api:api-common` | `2.73.0` | compile | `2.77.0` | `2.77.0` | `2.77.0` | **behind** | central |
| `com.google.api:gax` | `2.90.0` | compile | `2.94.0` | `2.94.0` | `2.94.0` | **behind** | central |
| `com.google.api:gax-grpc` | `2.90.0` | compile | `2.94.0` | `2.94.0` | `2.94.0` | **behind** | central |
| `com.google.api:gax-httpjson` | `2.90.0` | compile | `2.94.0` | `2.94.0` | `2.94.0` | **behind** | central |
| `com.google.api.grpc:grpc-google-common-protos` | `2.54.1` | compile | `2.85.0` | `2.85.0` | `2.85.0` | **behind** | central |
| `com.google.api.grpc:proto-google-cloud-parametermanager-v1` | `0.46.0` | compile | `0.50.0` | `0.50.0` | `0.50.0` | **behind** | central |
| `com.google.api.grpc:proto-google-cloud-secretmanager-v1` | `2.102.0` | compile | `2.106.0` | `2.106.0` | `2.106.0` | **behind** | central |
| `com.google.api.grpc:proto-google-cloud-secretmanager-v1beta1` | `2.102.0` | compile | `2.106.0` | `2.106.0` | `2.106.0` | **behind** | central |
| `com.google.api.grpc:proto-google-cloud-secretmanager-v1beta2` | `2.102.0` | compile | `2.106.0` | `2.106.0` | `2.106.0` | **behind** | central |
| `com.google.api.grpc:proto-google-common-protos` | `2.54.1`, `2.64.1`, `2.81.0` | compile | `2.85.0` | `2.85.0` | `2.85.0` | **behind** | central |
| `com.google.api.grpc:proto-google-iam-v1` | `1.76.0` | compile | `1.80.0` | `1.80.0` | `1.80.0` | **behind** | central |
| `com.google.auth:google-auth-library-credentials` | `1.57.0` | compile | `1.61.0` | `1.61.0` | `1.61.0` | **behind** | central |
| `com.google.auth:google-auth-library-oauth2-http` | `1.57.0` | compile | `1.61.0` | `1.61.0` | `1.61.0` | **behind** | central |
| `com.google.auto.value:auto-value-annotations` | `1.11.0` | compile | `1.11.1` | `1.11.1` | `1.11.1` | **behind** | central |
| `com.google.cloud:google-cloud-parametermanager` | `0.46.0` | compile | `0.50.0` | `0.50.0` | `0.50.0` | **behind** | central |
| `com.google.cloud:google-cloud-secretmanager` | `2.102.0` | compile | `2.106.0` | `2.106.0` | `2.106.0` | **behind** | central |
| `com.google.code.findbugs:annotations` | `3.0.1` | runtime | `3.0.1u2` | `3.0.1` | `3.0.1` | current | central |
| `com.google.code.findbugs:jsr305` | `3.0.2` | compile, runtime | `3.0.2` | `3.0.2` | `3.0.2` | current | central |
| `com.google.code.gson:gson` | `2.14.0` | compile, runtime | `2.15.0` | `2.15.0` | `2.15.0` | **behind** | central |
| `com.google.errorprone:error_prone_annotations` | `2.36.0`, `2.48.0`, `2.50.0`, `2.7.1` | compile, runtime | `2.54.0` | `2.54.0` | `2.54.0` | **behind** | central |
| `com.google.flatbuffers:flatbuffers-java` | `25.2.10` | runtime | `25.2.10` | `25.2.10` | `25.2.10` | current | central |
| `com.google.guava:failureaccess` | `1.0.1`, `1.0.2`, `1.0.3` | compile, runtime | `1.0.3` | `1.0.3` | `1.0.3` | **behind** | central |
| `com.google.guava:guava` | `31.0.1-jre`, `32.1.2-jre`, `32.1.3-jre`, `33.3.1-jre`, `33.4.8-jre`, `33.6.0-android`, `33.6.0-jre` | compile, runtime | `33.8.0-jre` | `23.0` | `33.8.0-jre` | *ahead of repo* | central |
| `com.google.guava:listenablefuture` | `9999.0-empty-to-avoid-conflict-with-guava` | compile, runtime | `9999.0-empty-to-avoid-conflict-with-guava` | `1.0` | `9999.0-empty-to-avoid-conflict-with-guava` | current | central |
| `com.google.http-client:google-http-client` | `2.2.0` | compile | `2.2.1` | `2.2.1` | `2.2.1` | **behind** | central |
| `com.google.http-client:google-http-client-gson` | `2.2.0` | compile | `2.2.1` | `2.2.1` | `2.2.1` | **behind** | central |
| `com.google.j2objc:j2objc-annotations` | `1.3`, `2.8`, `3.0.0`, `3.1` | compile, runtime | `3.1` | `3.1` | `3.1` | **behind** | central |
| `com.google.protobuf:protobuf-java` | `4.36.2` | compile, runtime | `5.38.0-RC1` | `4.37.1` | `5.38.0-RC1` | **behind** | central |
| `com.google.protobuf:protobuf-java-util` | `4.36.2` | compile | `5.38.0-RC1` | `4.37.1` | `5.38.0-RC1` | **behind** | central |
| `com.google.re2j:re2j` | `1.8` | runtime | `1.9` | `1.9` | `1.9` | **behind** | central |
| `com.jayway.jsonpath:json-path` | `3.0.0` | compile, test | `3.0.0` | `3.0.0` | `3.0.0` | current | central |
| `com.kameleoon:kameleoon-client-java` | `4.25.0` | compile | `4.28.1` | `4.28.1` | `4.28.1` | **behind** | central |
| `com.kameleoon:kameleoon-openfeature-java` | `0.0.1` | compile | `0.0.1` | `0.0.1` | `0.0.1` | current | central |
| `com.launchdarkly:launchdarkly-java-server-sdk` | `7.17.5` | compile | `7.20.0` | `7.20.0` | `7.20.0` | **behind** | central |
| `com.launchdarkly:launchdarkly-logging` | `1.1.1` | compile, runtime | `1.1.1` | `1.1.1` | `1.1.1` | current | central |
| `com.launchdarkly:launchdarkly-openfeature-serverprovider` | `2.0.0` | compile | `2.1.0` | `2.1.0` | `2.1.0` | **behind** | central |
| `com.launchdarkly:okhttp-eventsource` | `4.1.1`, `4.3.0` | compile, runtime | `6.0.1` | `6.0.1` | `6.0.1` | **behind** | central |
| `com.mixpanel:mixpanel-java` | `1.10.0` | compile | `1.13.1` | `1.13.1` | `1.13.1` | **behind** | central |
| `com.mixpanel:mixpanel-java-openfeature` | `0.2.0` | compile | `0.3.1` | `0.3.1` | `0.3.1` | **behind** | central |
| `com.networknt:json-schema-validator` | `1.5.9` | compile | `3.0.9` | `3.0.9` | `3.0.9` | **behind** | central |
| `com.octopus.openfeature:octopus-openfeature-provider` | `2.1.0` | compile | `2.1.0` | `2.1.0` | `2.1.0` | current | central |
| `com.optimizely.ab:core-api` | `4.7.0` | compile | `4.7.0` | `4.7.0` | `4.7.0` | current | central |
| `com.optimizely.ab:core-httpclient-impl` | `4.7.0` | compile | `4.7.0` | `4.7.0` | `4.7.0` | current | central |
| `com.sangupta:murmur` | `1.0.0` | compile | `1.0.0` | `1.0.0` | `1.0.0` | current | central |
| `com.spotify.confidence:confidence-proto` | `0.7.0` | compile | `0.7.0` | `0.7.0` | `0.7.0` | current | central |
| `com.spotify.confidence:openfeature-provider` | `0.7.0` | compile | `0.7.0` | `0.7.0` | `0.7.0` | current | central |
| `com.spotify.confidence:openfeature-provider-shared` | `0.7.0` | compile | `0.7.0` | `0.7.0` | `0.7.0` | current | central |
| `com.spotify.confidence:sdk-java` | `0.7.0` | compile | `0.7.0` | `0.7.0` | `0.7.0` | current | central |
| `com.squareup.okhttp3:logging-interceptor` | `5.5.1` | runtime | `5.5.1` | `5.5.1` | `5.5.1` | current | central |
| `com.squareup.okhttp3:mockwebserver` | `5.5.1` | test | `5.5.1` | `5.5.1` | `5.5.1` | current | central |
| `com.squareup.okhttp3:mockwebserver3` | `5.5.1` | test | `5.5.1` | `5.5.1` | `5.5.1` | current | central |
| `com.squareup.okhttp3:okhttp` | `5.5.1` | compile, runtime | `5.5.1` | `5.5.1` | `5.5.1` | current | central |
| `com.squareup.okhttp3:okhttp-jvm` | `5.5.1` | compile, runtime, test | `5.5.1` | `5.5.1` | `5.5.1` | current | central |
| `com.squareup.okhttp3:okhttp-sse` | `5.5.1` | compile, runtime | `5.5.1` | `5.5.1` | `5.5.1` | current | central |
| `com.squareup.okio:okio` | `3.18.1`, `3.4.0` | compile, runtime | `3.19.0` | `3.19.0` | `3.19.0` | **behind** | central |
| `com.squareup.okio:okio-jvm` | `3.18.1`, `3.4.0` | compile, runtime, test | `3.19.0` | `3.19.0` | `3.19.0` | **behind** | central |
| `com.squareup.retrofit2:converter-jackson` | `2.11.0` | runtime | `3.0.0` | `3.0.0` | `3.0.0` | **behind** | central |
| `com.squareup.retrofit2:retrofit` | `2.11.0` | runtime | `3.0.0` | `3.0.0` | `3.0.0` | **behind** | central |
| `com.statsig:ip3country` | `0.1.5` | runtime | `0.1.6` | `0.1.6` | `0.1.6` | **behind** | central |
| `com.statsig:serversdk` | `1.18.1` | compile | `3.2.2` | `3.2.2` | `3.2.2` | **behind** | central |
| `com.vaadin.external.google:android-json` | `0.0.20131108.vaadin1` | test | `0.0.20131108.vaadin1` | *n/a* | `0.0.20131108.vaadin1` | current | central |
| `com.vwo.sdk:vwo-fme-java-sdk` | `1.65.0` | compile | `1.85.0` | `1.85.0` | `1.85.0` | **behind** | central |
| `com.vwo.sdk:vwo-openfeature-provider-java` | `1.0.0` | compile | `1.0.0` | `1.0.0` | `1.0.0` | current | central |
| `commons-beanutils:commons-beanutils` | `1.11.0` | compile | `1.11.0` | `1.11.0` | `1.11.0` | current | central |
| `commons-codec:commons-codec` | `1.22.1` | compile, runtime | `1.23.0` | `1.23.0` | `1.23.0` | **behind** | central |
| `commons-collections:commons-collections` | `3.2.2` | compile | `20040616` | `20040616` | `20040616` | **behind** | central |
| `commons-digester:commons-digester` | `2.1` | compile | `2.1` | `2.1` | `2.1` | current | central |
| `commons-io:commons-io` | `2.22.0` | compile | `2.22.0` | `2.22.0` | `2.22.0` | current | central |
| `commons-logging:commons-logging` | `1.3.5`, `1.4.0` | compile | `1.4.0` | `1.4.0` | `1.4.0` | **behind** | central |
| `commons-validator:commons-validator` | `1.10.1` | compile | `1.11.0` | `1.11.0` | `1.11.0` | **behind** | central |
| `de.skuzzle:semantic-version` | `2.1.0` | compile | `2.1.1` | `2.1.1` | `2.1.1` | **behind** | central |
| `dev.cel:common` | `0.13.0` | runtime | `0.16.0` | `0.16.0` | `0.16.0` | **behind** | central |
| `dev.cel:protobuf` | `0.13.0` | runtime | `0.16.0` | `0.16.0` | `0.16.0` | **behind** | central |
| `dev.cel:runtime` | `0.13.0` | runtime | `0.16.0` | `0.16.0` | `0.16.0` | **behind** | central |
| `dev.failsafe:failsafe` | `3.3.2` | compile | `3.3.2` | `3.3.2` | `3.3.2` | current | central |
| `dev.openfeature:sdk` | `1.23.0` | compile | `1.23.0` | `1.23.0` | `1.23.0` | current | central |
| `dev.openfeature.contrib.providers:configcat` | `0.2.1` | compile | `0.2.1` | `0.2.1` | `0.2.1` | current | central |
| `dev.openfeature.contrib.providers:env-var` | `0.0.12` | compile, test | `0.0.12` | `0.0.12` | `0.0.12` | current | central |
| `dev.openfeature.contrib.providers:flagd` | `0.15.0` | compile | `0.15.1` | `0.15.1` | `0.15.1` | **behind** | central |
| `dev.openfeature.contrib.providers:flagsmith` | `0.0.13` | compile | `0.0.13` | `0.0.13` | `0.0.13` | current | central |
| `dev.openfeature.contrib.providers:flipt` | `0.1.4` | compile | `0.1.4` | `0.1.4` | `0.1.4` | current | central |
| `dev.openfeature.contrib.providers:gcp` | `0.0.2` | compile | `0.0.2` | `0.0.2` | `0.0.2` | current | central |
| `dev.openfeature.contrib.providers:go-feature-flag` | `2.0.2` | compile | `2.3.0` | `2.3.0` | `2.3.0` | **behind** | central |
| `dev.openfeature.contrib.providers:jsonlogic-eval-provider` | `1.3.0` | compile | `1.3.0` | `1.3.0` | `1.3.0` | current | central |
| `dev.openfeature.contrib.providers:multiprovider` | `0.0.3` | compile | `0.0.3` | `0.0.3` | `0.0.3` | current | central |
| `dev.openfeature.contrib.providers:ofrep` | `0.0.2` | compile | `0.0.2` | `0.0.2` | `0.0.2` | current | central |
| `dev.openfeature.contrib.providers:optimizely` | `1.0.0` | compile | `1.0.0` | `1.0.0` | `1.0.0` | current | central |
| `dev.openfeature.contrib.providers:statsig` | `0.2.1` | compile | `0.2.1` | `0.2.1` | `0.2.1` | current | central |
| `dev.openfeature.contrib.providers:unleash` | `0.1.3-alpha` | compile | `0.1.3-alpha` | *n/a* | `0.1.3-alpha` | current | central |
| `dev.openfeature.contrib.tools:flagd-api` | `1.0.0` | compile | `1.0.0` | `1.0.0` | `1.0.0` | current | central |
| `dev.openfeature.contrib.tools:flagd-core` | `3.0.0` | compile | `4.0.0` | `4.0.0` | `4.0.0` | **behind** | central |
| `io.featureflip:featureflip-java` | `2.14.0` | compile | `2.16.1` | `2.16.1` | `2.16.1` | **behind** | central |
| `io.featureflip:featureflip-openfeature` | `0.2.2` | compile | `0.2.3` | `0.2.3` | `0.2.3` | **behind** | central |
| `io.flipt:flipt-java` | `1.1.2` | compile | `1.4.0` | `1.4.0` | `1.4.0` | **behind** | central |
| `io.getunleash:unleash-client-java` | `12.3.2` | compile | `12.3.3` | `12.3.3` | `12.3.3` | **behind** | central |
| `io.getunleash:yggdrasil-engine` | `1.0.3` | compile | `1.0.4` | `1.0.4` | `1.0.4` | **behind** | central |
| `io.github.gzsombor:json-logic-java` | `1.1.3`, `1.1.6` | compile | `1.3.0` | `1.3.0` | `1.3.0` | **behind** | central |
| `io.github.jamsesso:json-logic-java` | `1.1.0` | compile | `1.1.0` | `1.1.0` | `1.1.0` | current | central |
| `io.github.kawamuray.wasmtime:wasmtime-java` | `0.19.0` | runtime | `0.19.0` | `0.19.0` | `0.19.0` | current | central |
| `io.github.lichtsinn:ageris-core` | `0.7.0` | compile | `0.7.0` | `0.7.0` | `0.7.0` | current | central |
| `io.github.lichtsinn:ageris-openfeature` | `0.7.0` | compile | `0.7.0` | `0.7.0` | `0.7.0` | current | central |
| `io.grpc:grpc-alts` | `1.84.1` | compile | `1.86.0` | `1.86.0` | `1.86.0` | **behind** | central |
| `io.grpc:grpc-api` | `1.84.1` | compile | `1.86.0` | `1.86.0` | `1.86.0` | **behind** | central |
| `io.grpc:grpc-auth` | `1.84.1` | compile | `1.86.0` | `1.86.0` | `1.86.0` | **behind** | central |
| `io.grpc:grpc-context` | `1.84.1` | compile, runtime | `1.86.0` | `1.86.0` | `1.86.0` | **behind** | central |
| `io.grpc:grpc-core` | `1.84.1` | compile | `1.86.0` | `1.86.0` | `1.86.0` | **behind** | central |
| `io.grpc:grpc-googleapis` | `1.84.1` | runtime | `1.86.0` | `1.86.0` | `1.86.0` | **behind** | central |
| `io.grpc:grpc-inprocess` | `1.84.1` | compile | `1.86.0` | `1.86.0` | `1.86.0` | **behind** | central |
| `io.grpc:grpc-netty-shaded` | `1.84.1` | compile | `1.86.0` | `1.86.0` | `1.86.0` | **behind** | central |
| `io.grpc:grpc-protobuf` | `1.84.1` | compile | `1.86.0` | `1.86.0` | `1.86.0` | **behind** | central |
| `io.grpc:grpc-protobuf-lite` | `1.84.1` | runtime | `1.86.0` | `1.86.0` | `1.86.0` | **behind** | central |
| `io.grpc:grpc-services` | `1.84.1` | runtime | `1.86.0` | `1.86.0` | `1.86.0` | **behind** | central |
| `io.grpc:grpc-stub` | `1.84.1` | compile | `1.86.0` | `1.86.0` | `1.86.0` | **behind** | central |
| `io.grpc:grpc-util` | `1.84.1` | runtime | `1.86.0` | `1.86.0` | `1.86.0` | **behind** | central |
| `io.grpc:grpc-xds` | `1.84.1` | runtime | `1.86.0` | `1.86.0` | `1.86.0` | **behind** | central |
| `io.juspay.superposition:bindings` | `0.118.2` | runtime | `0.122.0` | `0.122.0` | `0.122.0` | **behind** | central |
| `io.juspay.superposition:openfeature-provider` | `0.118.2` | compile | `0.122.0` | `0.122.0` | `0.122.0` | **behind** | central |
| `io.juspay.superposition:sdk` | `0.118.2` | runtime | `0.122.0` | `0.122.0` | `0.122.0` | **behind** | central |
| `io.micrometer:micrometer-commons` | `1.18.1` | compile | `1.18.1` | `1.18.1` | `1.18.1` | current | central |
| `io.micrometer:micrometer-core` | `1.18.1` | compile | `1.18.1` | `1.18.1` | `1.18.1` | current | central |
| `io.micrometer:micrometer-jakarta9` | `1.18.1` | compile | `1.18.1` | `1.18.1` | `1.18.1` | current | central |
| `io.micrometer:micrometer-observation` | `1.18.1` | compile | `1.18.1` | `1.18.1` | `1.18.1` | current | central |
| `io.opencensus:opencensus-api` | `0.31.1` | compile | `0.31.1` | `0.31.1` | `0.31.1` | current | central |
| `io.opencensus:opencensus-contrib-http-util` | `0.31.1` | compile | `0.31.1` | `0.31.1` | `0.31.1` | current | central |
| `io.opentelemetry:opentelemetry-api` | `1.68.0` | compile | `1.69.1` | `1.69.1` | `1.69.1` | **behind** | central |
| `io.opentelemetry:opentelemetry-common` | `1.68.0` | compile | `1.69.1` | `1.69.1` | `1.69.1` | **behind** | central |
| `io.opentelemetry:opentelemetry-context` | `1.68.0` | compile | `1.69.1` | `1.69.1` | `1.69.1` | **behind** | central |
| `io.perfmark:perfmark-api` | `0.27.0` | runtime | `0.27.0` | `0.27.0` | `0.27.0` | current | central |
| `io.reactivex.rxjava3:rxjava` | `3.1.12` | compile | `3.1.13-RC3` | `3.1.12` | `3.1.13-RC3` | current | central |
| `io.rollout.rox:rox-java-core` | `6.0.0` | compile | `6.0.2` | `6.0.2` | `6.0.2` | **behind** | central |
| `io.rollout.rox:rox-java-server` | `6.0.0` | compile | `6.0.0` | `6.0.0` | `6.0.0` | current | central |
| `io.split.client:java-client` | `4.19.1` | compile | `4.19.1` | `4.19.1` | `4.19.1` | current | central |
| `io.split.openfeature:split-openfeature-provider` | `1.2.2` | compile | `1.3.0` | `1.3.0` | `1.3.0` | **behind** | central |
| `io.swagger.core.v3:swagger-annotations` | `2.2.18` | runtime | `3.0.0` | `3.0.0` | `3.0.0` | **behind** | central |
| `jakarta.activation:jakarta.activation-api` | `2.1.4` | test | `2.2.0-M3` | `2.1.4` | `2.2.0-M3` | current | central |
| `jakarta.annotation:jakarta.annotation-api` | `3.0.0` | compile | `3.0.0` | `3.0.0` | `3.0.0-M1` | current | central |
| `jakarta.xml.bind:jakarta.xml.bind-api` | `4.0.5` | test | `4.1.0-M2` | `4.0.6` | `4.1.0-M2` | **behind** | central |
| `javax.annotation:javax.annotation-api` | `1.3.2` | compile | `1.3.2` | `1.3.2` | `1.3.2` | current | central |
| `javax.cache:cache-api` | `1.1.1` | compile | `1.1.1` | `1.1.1` | `1.1.1` | current | central |
| `javax.json:javax.json-api` | `1.1.4` | compile | `1.1.4` | `1.1.4` | `1.1.4` | current | central |
| `javax.servlet:javax.servlet-api` | `4.0.1` | compile | `4.0.1` | `4.0.1` | `4.0.1` | current | central |
| `junit:junit` | `4.13.2` | test | `4.13.2` | `4.13.2` | `4.13.2` | current | central |
| `net.bytebuddy:byte-buddy` | `1.18.17` | compile, test | `1.18.18-jdk5` | `1.18.18` | `1.18.18-jdk5` | **behind** | central |
| `net.bytebuddy:byte-buddy-agent` | `1.18.17` | test | `1.18.18-jdk5` | `1.18.18` | `1.18.18-jdk5` | **behind** | central |
| `net.java.dev.jna:jna` | `5.13.0` | runtime | `5.19.1` | `5.19.1` | `5.19.1` | **behind** | central |
| `net.jcip:jcip-annotations` | `1.0` | runtime | *n/a* | *n/a* | *n/a* | *not found* | - |
| `net.minidev:accessors-smart` | `2.6.1` | runtime, test | `2.6.1` | `2.6.1` | `2.6.1` | current | central |
| `net.minidev:json-smart` | `2.6.1` | runtime, test | `2.6.1` | `2.6.1` | `2.6.1` | current | central |
| `org.apache.commons:commons-collections4` | `4.4`, `4.5.0` | compile, runtime | `4.6.0` | `4.6.0` | `4.6.0` | **behind** | central |
| `org.apache.commons:commons-lang3` | `3.21.0` | compile, test | `3.22.0` | `3.22.0` | `3.22.0` | **behind** | central |
| `org.apache.commons:commons-math3` | `3.6.1` | runtime | `3.6.1` | `3.6.1` | `3.6.1` | current | central |
| `org.apache.httpcomponents:httpclient` | `4.5.14` | compile, runtime | `4.5.14` | `4.5.14` | `4.5.14` | current | central |
| `org.apache.httpcomponents:httpcore` | `4.4.16` | compile, runtime | `4.4.16` | `4.4.16` | `4.4.16` | current | central |
| `org.apache.httpcomponents.client5:httpclient5` | `5.6.5` | compile | `5.7` | `5.7` | `5.7-beta1` | **behind** | central |
| `org.apache.httpcomponents.core5:httpcore5` | `5.4.4` | compile | `5.5.1` | `5.5.1` | `5.5.1` | **behind** | central |
| `org.apache.httpcomponents.core5:httpcore5-h2` | `5.4.4` | compile | `5.5.1` | `5.5.1` | `5.5.1` | **behind** | central |
| `org.apache.logging.log4j:log4j-api` | `2.26.1` | compile | `3.0.0-beta2` | `2.26.1` | `3.0.0-beta2` | current | central |
| `org.apache.logging.log4j:log4j-to-slf4j` | `2.26.1` | compile | `3.0.0-beta2` | `2.26.1` | `3.0.0-beta2` | current | central |
| `org.apache.maven:maven-artifact` | `3.6.3` | compile | `4.0.0-rc-7` | `3.10.3` | `4.0.0-rc-7` | **behind** | central |
| `org.apiguardian:apiguardian-api` | `1.1.2` | test | `1.1.2` | `1.1.2` | `1.1.2` | current | central |
| `org.aspectj:aspectjweaver` | `1.9.27` | compile | `1.9.27` | `1.9.27` | `1.9.27` | current | central |
| `org.assertj:assertj-core` | `3.27.7` | test | `4.0.0-M1` | `3.27.7` | `4.0.0-M1` | current | central |
| `org.awaitility:awaitility` | `4.3.0` | test | `4.4.1` | `4.4.1` | `4.4.1` | **behind** | central |
| `org.checkerframework:checker-qual` | `3.12.0`, `3.33.0`, `3.37.0`, `3.43.0` | compile, runtime | `4.5.0` | `4.5.0` | `4.5.0` | **behind** | central |
| `org.codehaus.mojo:animal-sniffer-annotations` | `1.27` | compile | `1.30.0` | `1.30.0` | `1.30.0` | **behind** | central |
| `org.codehaus.plexus:plexus-utils` | `3.2.1` | compile | `4.3.0` | `4.3.0` | `4.3.0` | **behind** | central |
| `org.conscrypt:conscrypt-openjdk-uber` | `2.6.2` | compile | `2.10.0` | `2.10.0` | `2.10.0` | **behind** | central |
| `org.glassfish:javax.json` | `1.1.4` | compile | `1.1.4` | `1.1.4` | `1.1.4` | current | central |
| `org.hamcrest:hamcrest` | `3.0` | test | `3.0` | `3.0` | `3.0-rc1` | current | central |
| `org.hamcrest:hamcrest-core` | `3.0` | test | `3.0` | `3.0` | `3.0-rc1` | current | central |
| `org.hdrhistogram:HdrHistogram` | `2.2.2` | runtime | `2.2.2` | `2.2.2` | `2.2.2` | current | central |
| `org.jetbrains:annotations` | `13.0`, `23.0.0`, `24.0.0`, `26.1.0` | compile, runtime, test | `26.1.0` | `26.1.0` | `26.1.0` | **behind** | central |
| `org.jetbrains.kotlin:kotlin-stdlib` | `2.4.21` | compile, runtime, test | `2.5.20-Beta1` | `2.5.0` | `2.5.20-Beta1` | **behind** | central |
| `org.jetbrains.kotlin:kotlin-stdlib-common` | `1.8.0` | compile | `2.5.20-Beta1` | `2.5.0` | `2.5.20-Beta1` | **behind** | central |
| `org.jetbrains.kotlin:kotlin-stdlib-jdk7` | `2.4.21` | compile | `2.5.20-Beta1` | `2.5.0` | `2.5.20-Beta1` | **behind** | central |
| `org.jetbrains.kotlin:kotlin-stdlib-jdk8` | `2.4.21` | compile | `2.5.20-Beta1` | `2.5.0` | `2.5.20-Beta1` | **behind** | central |
| `org.jetbrains.kotlinx:kotlinx-coroutines-core-jvm` | `1.11.0` | runtime | `1.12.0-rc01` | `1.11.0` | `1.12.0-rc01` | current | central |
| `org.jetbrains.kotlinx:kotlinx-coroutines-jdk8` | `1.11.0` | runtime | `1.12.0-rc01` | `1.11.0` | `1.12.0-rc01` | current | central |
| `org.json:json` | `20250517`, `20260814` | compile | `20261213` | `20261213` | `20261213` | **behind** | central |
| `org.jspecify:jspecify` | `1.0.1` | compile | `1.0.1` | `1.0.1` | `1.0.1` | current | central |
| `org.junit.jupiter:junit-jupiter` | `6.1.3` | test | `6.2.0-M1` | `6.1.3` | `6.2.0-M1` | current | central |
| `org.junit.jupiter:junit-jupiter-api` | `6.1.3` | test | `6.2.0-M1` | `6.1.3` | `6.2.0-M1` | current | central |
| `org.junit.jupiter:junit-jupiter-engine` | `6.1.3` | test | `6.2.0-M1` | `6.1.3` | `6.2.0-M1` | current | central |
| `org.junit.jupiter:junit-jupiter-params` | `6.1.3` | test | `6.2.0-M1` | `6.1.3` | `6.2.0-M1` | current | central |
| `org.junit.platform:junit-platform-commons` | `6.1.3` | test | `6.2.0-M1` | `6.1.3` | `6.2.0-M1` | current | central |
| `org.junit.platform:junit-platform-engine` | `6.1.3` | test | `6.2.0-M1` | `6.1.3` | `6.2.0-M1` | current | central |
| `org.mockito:mockito-core` | `5.24.0` | test | `5.25.0` | `5.25.0` | `5.25.0` | **behind** | central |
| `org.mockito:mockito-junit-jupiter` | `5.24.0` | test | `5.25.0` | `5.25.0` | `5.25.0` | **behind** | central |
| `org.objenesis:objenesis` | `3.3` | test | `3.6` | `3.6` | `3.6` | **behind** | central |
| `org.opentest4j:opentest4j` | `1.3.0` | test | `1.3.0` | `1.3.0` | `1.3.0-RC2` | current | central |
| `org.ow2.asm:asm` | `9.11.1` | runtime, test | `9.11.1` | `9.11.1` | `9.11.1` | current | central |
| `org.projectlombok:lombok` | `1.18.48` | provided | `1.18.48` | `1.18.48` | `1.18.48` | current | central |
| `org.reactivestreams:reactive-streams` | `1.0.4` | compile | `1.0.4` | `1.0.4` | `1.0.4` | current | central |
| `org.semver4j:semver4j` | `5.8.0` | compile | `6.2.0` | `6.2.0` | `6.2.0` | **behind** | central |
| `org.simpleframework:simple-common` | `6.0.1` | compile | `6.0.1` | `6.0.1` | `6.0.1` | current | central |
| `org.simpleframework:simple-http` | `6.0.1` | compile | `6.0.1` | `6.0.1` | `6.0.1` | current | central |
| `org.simpleframework:simple-transport` | `6.0.1` | compile | `6.0.1` | `6.0.1` | `6.0.1` | current | central |
| `org.skyscreamer:jsonassert` | `1.5.3` | test | `2.0-rc1` | `1.5.3` | `2.0-rc1` | current | central |
| `org.slf4j:jul-to-slf4j` | `2.0.20` | compile | `2.1.0-alpha1` | `2.0.20` | `2.1.0-alpha1` | current | central |
| `org.slf4j:slf4j-api` | `2.0.20` | compile | `2.1.0-alpha1` | `2.0.20` | `2.1.0-alpha1` | current | central |
| `org.springframework:spring-aop` | `7.1.1` | compile | `7.1.1` | `7.1.1` | `7.1.1` | current | central |
| `org.springframework:spring-beans` | `7.1.1` | compile | `7.1.1` | `7.1.1` | `7.1.1` | current | central |
| `org.springframework:spring-context` | `7.1.1` | compile | `7.1.1` | `7.1.1` | `7.1.1` | current | central |
| `org.springframework:spring-core` | `7.1.1` | compile | `7.1.1` | `7.1.1` | `7.1.1` | current | central |
| `org.springframework:spring-expression` | `7.1.1` | compile | `7.1.1` | `7.1.1` | `7.1.1` | current | central |
| `org.springframework:spring-test` | `7.1.1` | test | `7.1.1` | `7.1.1` | `7.1.1` | current | central |
| `org.springframework:spring-web` | `7.1.1` | compile | `7.1.1` | `7.1.1` | `7.1.1` | current | central |
| `org.springframework.boot:spring-boot` | `4.2.1` | compile | `4.2.1` | `4.2.1` | `4.2.1` | current | central |
| `org.springframework.boot:spring-boot-actuator` | `4.2.1` | compile | `4.2.1` | `4.2.1` | `4.2.1` | current | central |
| `org.springframework.boot:spring-boot-actuator-autoconfigure` | `4.2.1` | compile | `4.2.1` | `4.2.1` | `4.2.1` | current | central |
| `org.springframework.boot:spring-boot-autoconfigure` | `4.2.1` | compile | `4.2.1` | `4.2.1` | `4.2.1` | current | central |
| `org.springframework.boot:spring-boot-autoconfigure-processor` | `4.2.1` | compile | `4.2.1` | `4.2.1` | `4.2.1` | current | central |
| `org.springframework.boot:spring-boot-configuration-processor` | `4.2.1` | compile | `4.2.1` | `4.2.1` | `4.2.1` | current | central |
| `org.springframework.boot:spring-boot-health` | `4.2.1` | compile | `4.2.1` | `4.2.1` | `4.2.1` | current | central |
| `org.springframework.boot:spring-boot-micrometer-metrics` | `4.2.1` | compile | `4.2.1` | `4.2.1` | `4.2.1` | current | central |
| `org.springframework.boot:spring-boot-micrometer-observation` | `4.2.1` | compile | `4.2.1` | `4.2.1` | `4.2.1` | current | central |
| `org.springframework.boot:spring-boot-security` | `4.2.1` | compile | `4.2.1` | `4.2.1` | `4.2.1` | current | central |
| `org.springframework.boot:spring-boot-starter` | `4.2.1` | compile | `4.2.1` | `4.2.1` | `4.2.1` | current | central |
| `org.springframework.boot:spring-boot-starter-actuator` | `4.2.1` | compile | `4.2.1` | `4.2.1` | `4.2.1` | current | central |
| `org.springframework.boot:spring-boot-starter-aspectj` | `4.2.1` | compile | `4.2.1` | `4.2.1` | `4.2.1` | current | central |
| `org.springframework.boot:spring-boot-starter-logging` | `4.2.1` | compile | `4.2.1` | `4.2.1` | `4.2.1` | current | central |
| `org.springframework.boot:spring-boot-starter-micrometer-metrics` | `4.2.1` | compile | `4.2.1` | `4.2.1` | `4.2.1` | current | central |
| `org.springframework.boot:spring-boot-starter-security` | `4.2.1` | compile | `4.2.1` | `4.2.1` | `4.2.1` | current | central |
| `org.springframework.boot:spring-boot-starter-test` | `4.2.1` | test | `4.2.1` | `4.2.1` | `4.2.1` | current | central |
| `org.springframework.boot:spring-boot-test` | `4.2.1` | test | `4.2.1` | `4.2.1` | `4.2.1` | current | central |
| `org.springframework.boot:spring-boot-test-autoconfigure` | `4.2.1` | test | `4.2.1` | `4.2.1` | `4.2.1` | current | central |
| `org.springframework.security:spring-security-config` | `7.2.1` | compile | `7.2.1` | `7.2.1` | `7.2.1` | current | central |
| `org.springframework.security:spring-security-core` | `7.2.1` | compile | `7.2.1` | `7.2.1` | `7.2.1` | current | central |
| `org.springframework.security:spring-security-crypto` | `7.2.1` | compile | `7.2.1` | `7.2.1` | `7.2.1` | current | central |
| `org.springframework.security:spring-security-test` | `7.2.1` | test | `7.2.1` | `7.2.1` | `7.2.1` | current | central |
| `org.springframework.security:spring-security-web` | `7.2.1` | compile | `7.2.1` | `7.2.1` | `7.2.1` | current | central |
| `org.threeten:threeten-extra` | `1.8.0` | runtime | `1.11.0` | `1.11.0` | `1.11.0` | **behind** | central |
| `org.threeten:threetenbp` | `1.7.0` | compile | `1.7.5` | `1.7.5` | `1.7.5` | **behind** | central |
| `org.xmlunit:xmlunit-core` | `2.14.0` | test | `2.14.1` | `2.14.1` | `2.14.1` | **behind** | central |
| `org.yaml:snakeyaml` | `2.7` | compile | `2.7` | `2.7` | `2.7` | current | central |
| `software.amazon.eventstream:eventstream` | `1.0.1` | runtime | `1.0.1` | `1.0.1` | `1.0.1` | current | central |
| `software.amazon.smithy:smithy-aws-traits` | `1.55.0` | runtime | `1.75.1` | `1.75.1` | `1.75.1` | **behind** | central |
| `software.amazon.smithy:smithy-diff` | `1.55.0` | runtime | `1.75.1` | `1.75.1` | `1.75.1` | **behind** | central |
| `software.amazon.smithy:smithy-model` | `1.55.0` | runtime | `1.75.1` | `1.75.1` | `1.75.1` | **behind** | central |
| `software.amazon.smithy:smithy-utils` | `1.55.0` | runtime | `1.75.1` | `1.75.1` | `1.75.1` | **behind** | central |
| `software.amazon.smithy:smithy-validation-model` | `1.54.0` | runtime | `1.75.1` | `1.75.1` | `1.75.1` | **behind** | central |
| `software.amazon.smithy.java:auth-api` | `0.0.1` | runtime | `1.9.1` | `1.9.1` | `1.9.1` | **behind** | central |
| `software.amazon.smithy.java:aws-client-restjson` | `0.0.1` | runtime | `1.9.1` | `1.9.1` | `1.9.1` | **behind** | central |
| `software.amazon.smithy.java:client-core` | `0.0.1` | runtime | `1.9.1` | `1.9.1` | `1.9.1` | **behind** | central |
| `software.amazon.smithy.java:client-http` | `0.0.1` | runtime | `1.9.1` | `1.9.1` | `1.9.1` | **behind** | central |
| `software.amazon.smithy.java:client-http-binding` | `0.0.1` | runtime | `1.9.1` | `1.9.1` | `1.9.1` | **behind** | central |
| `software.amazon.smithy.java:context` | `0.0.1` | runtime | `1.9.1` | `1.9.1` | `1.9.1` | **behind** | central |
| `software.amazon.smithy.java:core` | `0.0.1` | runtime | `1.9.1` | `1.9.1` | `1.9.1` | **behind** | central |
| `software.amazon.smithy.java:event-streams` | `0.0.1` | runtime | `0.0.1` | `0.0.1` | `0.0.1` | current | central |
| `software.amazon.smithy.java:framework-errors` | `0.0.1` | runtime | `1.9.1` | `1.9.1` | `1.9.1` | **behind** | central |
| `software.amazon.smithy.java:http-api` | `0.0.1` | runtime | `1.9.1` | `1.9.1` | `1.9.1` | **behind** | central |
| `software.amazon.smithy.java:http-binding` | `0.0.1` | runtime | `1.9.1` | `1.9.1` | `1.9.1` | **behind** | central |
| `software.amazon.smithy.java:io` | `0.0.1` | runtime | `1.9.1` | `1.9.1` | `1.9.1` | **behind** | central |
| `software.amazon.smithy.java:json-codec` | `0.0.1` | runtime | `1.9.1` | `1.9.1` | `1.9.1` | **behind** | central |
| `software.amazon.smithy.java:logging` | `0.0.1` | runtime | `1.9.1` | `1.9.1` | `1.9.1` | **behind** | central |
| `software.amazon.smithy.java:retries-api` | `0.0.1` | runtime | `1.9.1` | `1.9.1` | `1.9.1` | **behind** | central |

## Notes and caveats

- `versions-maven-plugin:display-property-updates` reports **no** property updates for
  this reactor. That goal suppresses *major* upgrades by default, so it cannot and does
  not agree with the **behind** rows above; the tables here come from the raw
  `maven-metadata.xml` version lists and therefore do include major jumps.
- `dev.openfeature:sdk` and the `dev.openfeature.contrib.providers:*` artifacts are
  compiled against one another and break at **runtime**, not compile time, when they
  drift apart. Upgrade that family as one lockstep change and re-run the whole reactor
  afterwards - modules after the first failure are skipped, which hides every
  downstream provider module.
- *pre-release/qualified pin* is informational: the build deliberately pins a qualified
  version (an `-alpha`, `-rc`, `-jre`, `-android` ... build). Compare `latest plain`
  before treating it as a defect.
- *by BOM* in the `pinned` column means the POM states no version; it arrives via
  `spring-boot-dependencies` or `spring-boot-openfeature-dependencies`. The `in use`
  column is the truth for those rows.
- A coordinate listed with several `in use` values resolves differently per module; all
  observed versions are shown in one row.
- *not found* means no repository declared by the build returned content-verified
  metadata for that coordinate.
- A local `~/.m2` cache directory is **not** evidence that a version exists. A folder
  holding only `<artifact>-<version>.jar.lastUpdated` / `.pom.lastUpdated` markers is a
  record of a *failed* fetch, not an artifact. The GrowthBook SDK cache shows a
  `0.11.1` directory of exactly that kind while the repository index publishes no such
  version (`<release>` is `0.11.0`, and `0.11.1` is absent from its version list) - so
  trust the `maven-metadata.xml` columns above over a directory listing.
- The `examples/` aggregator is **profile gated** (`-P examples`) and parents off
  `examples/pom.xml`, not the root pom. Its coordinates are audited here from the POM
  bytes, but they are absent from `in use` and from any default-reactor Maven report,
  because the default reactor does not build that tree. Its own `revision` and
  `sprindoc-openapi.version` properties resolve through that parent chain.
- Coverage: plugins, properties, parents/BOM imports and declared dependencies are the
  audit proper; Appendix A is the transitive closure, included so an upgrade review can
  see what a bump would actually move.

## Reproducing

The audit ships as a set of scripts; run them from their own directory with the
repository as the working directory. Scratch (fetched metadata, maven logs) lands in
one temporary dir shared by every step; override `VERSION_AUDIT_TMP`, `VERSION_AUDIT_DOC`
or `MVN` if the defaults do not suit your layout.

```bash
SK=<the directory holding these scripts>   # the skill's scripts/ directory
TMP=${VERSION_AUDIT_TMP:-target/version-audit}
MVN=${MVN:-$(test -f ./mvnw && echo ./mvnw || echo mvn)}
mkdir -p "$TMP"
python3 "$SK/step1_coords.py"
# let maven log its own repository traffic, then read the roots out of that log
"$MVN" -B -U org.codehaus.mojo:versions-maven-plugin:2.21.0:display-property-updates > "$TMP/props.log" 2>&1
"$MVN" -B dependency:list > "$TMP/deplist.log" 2>&1
# maven's effective-pom print, for the version a parent pins on a plugin that
# declares none itself; a profile gated sub-reactor must be asked for explicitly
"$MVN" -B -P examples help:effective-pom > "$TMP/effpom.log" 2>&1
python3 "$SK/step2_download.py"
python3 "$SK/step3_doc.py"
```

Two self checks ship with it; both are independent of the renderer:

```bash
python3 "$SK/verify_ordering.py"   # re-derives ordering independently; checks latest-any maximality
python3 "$SK/crosscheck.py"          # 'behind' verdicts vs maven's own versions plugin report
```
