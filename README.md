# Spring Boot OpenFeature

[![Release build](https://github.com/iromu/spring-boot-openfeature/actions/workflows/release.yml/badge.svg?branch=main)](https://github.com/iromu/spring-boot-openfeature/actions/workflows/release.yml)
[![Snapshot build](https://github.com/iromu/spring-boot-openfeature/actions/workflows/snapshots.yml/badge.svg?branch=main)](https://github.com/iromu/spring-boot-openfeature/actions/workflows/snapshots.yml)
[![Coveralls](https://img.shields.io/coverallsCoverage/github/iromu/spring-boot-openfeature)](https://coveralls.io/github/iromu/spring-boot-openfeature?branch=main)
[![Maven Central](https://img.shields.io/maven-central/v/org.iromu.openfeature/spring-boot-openfeature?label=Release)](https://repo1.maven.org/maven2/org/iromu/openfeature/)
[![Maven Snapshot](https://img.shields.io/maven-metadata/v?metadataUrl=https%3A%2F%2Fcentral.sonatype.com%2Frepository%2Fmaven-snapshots%2Forg%2Firomu%2Fopenfeature%2Fspring-boot-openfeature%2Fmaven-metadata.xml&label=Snapshot)](https://central.sonatype.com/service/rest/repository/browse/maven-snapshots/org/iromu/openfeature/)

**Feature flags for Spring Boot, without wiring the OpenFeature SDK yourself.**
[OpenFeature](https://openfeature.dev/) is a vendor-neutral standard for feature flag management;
this project is its Spring Boot integration. Add a provider starter, set a few
`spring.openfeature.*` properties, and a ready `dev.openfeature.sdk.Client` bean appears in your
application context. Customizer hooks let you adjust every auto-configured bean, and switching
flag backends means swapping one dependency.

- **Auto-configuration** — the `Client` bean appears as soon as a `FeatureProvider` is on the
  context. An Actuator health indicator reports provider health, and when Spring Security is on
  the classpath, `userId` and `authorities` join every evaluation context automatically.
- **Declarative flags** — `@ToggleOnFlag` gates a method or class on a flag: SpEL attributes feed
  the evaluation context and `orElse` names a fallback method.
- **29 provider starters** — one per backend (Unleash, LaunchDarkly, Flagsmith, Statsig, …), each
  configured under its own `spring.openfeature.<provider>.*` prefix.

## Getting Started

Requires Java 17.

### 1. Add the dependency

Every provider ships its own starter. For Unleash (Maven):

```xml
<dependencies>
    <dependency>
        <groupId>org.iromu.openfeature</groupId>
        <artifactId>spring-boot-starter-openfeature-unleash</artifactId>
    </dependency>
</dependencies>

<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.iromu.openfeature</groupId>
            <artifactId>spring-boot-openfeature-dependencies</artifactId>
            <version>${spring-boot-openfeature.version}</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```

Gradle:

```groovy
dependencyManagement {
    imports {
        mavenBom "org.iromu.openfeature:spring-boot-openfeature-dependencies:${springBootOpenFeatureVersion}"
    }
}

dependencies {
    implementation 'org.iromu.openfeature:spring-boot-starter-openfeature-unleash'
}
```

The BOM pins the OpenFeature SDK and every provider library version, so you declare no versions
yourself.

### 2. Configure the provider

Each starter configures under `spring.openfeature.<provider>.*`. For Unleash:

```yaml
spring:
  openfeature:
    unleash:
      app-name: my-application
      environment: development
      unleash-api: http://unleash-instance:4242/api/
      unleash-token: 'default:development.your-api-key'
```

Every starter also honors `spring.openfeature.<provider>.enabled` to switch its auto-configuration
on or off. The full property set per provider lives in its README, linked from the
[provider table](#openfeature-providers) below.

### 3. Evaluate flags

Inject the auto-configured `Client`:

```java
import java.util.Map;

import dev.openfeature.sdk.Client;
import dev.openfeature.sdk.ImmutableContext;
import dev.openfeature.sdk.Value;

@RestController
@RequestMapping("/feature")
public class FeatureController {

    private final Client client;

    public FeatureController(Client client) {
        this.client = client;
    }

    @GetMapping("{name}")
    public Boolean feature(@PathVariable("name") final String name) {
        return this.client.getBooleanValue(name, false);
    }

    @GetMapping("user/{id}")
    public Boolean featureOnUserId(@PathVariable("id") final String id) {
        return this.client.getBooleanValue("users-flag", false,
                new ImmutableContext(Map.of("userId", new Value(id))));
    }
}
```

### 4. Gate code with `@ToggleOnFlag`

`@ToggleOnFlag` (from `org.iromu.openfeature.boot.aop`) conditionally executes a method based on a
flag. `attributes` accepts a SpEL map evaluated into the flag evaluation context; `orElse` names a
fallback method invoked when the flag evaluates to `false`. It applies to methods and to entire
classes:

```java
import org.iromu.openfeature.boot.aop.ToggleOnFlag;

@RestController
@RequestMapping("/feature")
public class UserController {

    @GetMapping("annotated/user/{id}")
    @ToggleOnFlag(key = "users-flag", attributes = "{'userId': #id}", orElse = "featureOnUserIdDisabled")
    public String featureOnUserIdAnnotated(@PathVariable("id") final String id) {
        return "User allowed";
    }

    public String featureOnUserIdDisabled(final String id) {
        return "User not allowed";
    }
}
```

How the aspect resolves flags and fallback methods is documented in
[docs/architecture.md](docs/architecture.md).

## OpenFeature Providers

Each backend has its own starter module. Versions are the pins in the root [`pom.xml`](pom.xml);
each starter's README documents its full configuration surface.

| Provider       | Version      | Starter artifact                             | Documentation |
|----------------|--------------|----------------------------------------------|---------------|
| Ageris         | 0.7.0        | `spring-boot-starter-openfeature-ageris`     | [README](spring-boot-starter-openfeature-ageris/README.md) |
| CloudBees      | 1.0.1        | `spring-boot-starter-openfeature-cloudbees`  | [README](spring-boot-starter-openfeature-cloudbees/README.md) |
| ConfigCat      | 0.2.1        | `spring-boot-starter-openfeature-configcat`  | [README](spring-boot-starter-openfeature-configcat/README.md) |
| ConfigDirector | 1.4.0        | `spring-boot-starter-openfeature-configdirector` | [README](spring-boot-starter-openfeature-configdirector/README.md) |
| Confidence     | 0.7.0        | `spring-boot-starter-openfeature-confidence` | [README](spring-boot-starter-openfeature-confidence/README.md) |
| Datadog        | 1.68.1       | `spring-boot-starter-openfeature-datadog`    | [README](spring-boot-starter-openfeature-datadog/README.md) |
| DevCycle       | 2.10.1       | `spring-boot-starter-openfeature-devcycle`   | [README](spring-boot-starter-openfeature-devcycle/README.md) |
| Env Var        | 0.0.12       | `spring-boot-starter-openfeature-envvar`     | [README](spring-boot-starter-openfeature-envvar/README.md) |
| FeatBit        | 1.0.0        | `spring-boot-starter-openfeature-featbit`    | [README](spring-boot-starter-openfeature-featbit/README.md) |
| Featureflip    | 0.2.2        | `spring-boot-starter-openfeature-featureflip` | [README](spring-boot-starter-openfeature-featureflip/README.md) |
| flagd          | 0.15.0       | `spring-boot-starter-openfeature-flagd`      | [README](spring-boot-starter-openfeature-flagd/README.md) |
| Flagsmith      | 0.0.13       | `spring-boot-starter-openfeature-flagsmith`  | [README](spring-boot-starter-openfeature-flagsmith/README.md) |
| Flipt          | 0.1.4        | `spring-boot-starter-openfeature-flipt`      | [README](spring-boot-starter-openfeature-flipt/README.md) |
| GCP            | 0.0.2        | `spring-boot-starter-openfeature-gcp`        | [README](spring-boot-starter-openfeature-gcp/README.md) |
| GoFeatureFlag  | 2.0.2        | `spring-boot-starter-openfeature-gofeatureflag` | [README](spring-boot-starter-openfeature-gofeatureflag/README.md) |
| GrowthBook     | 0.0.2        | `spring-boot-starter-openfeature-growthbook` | [README](spring-boot-starter-openfeature-growthbook/README.md) |
| JsonLogic      | 1.3.0        | `spring-boot-starter-openfeature-jsonlogic`  | [README](spring-boot-starter-openfeature-jsonlogic/README.md) |
| Kameleoon      | 0.0.1        | `spring-boot-starter-openfeature-kameleoon`  | [README](spring-boot-starter-openfeature-kameleoon/README.md) |
| LaunchDarkly   | 2.0.0        | `spring-boot-starter-openfeature-launchdarkly` | [README](spring-boot-starter-openfeature-launchdarkly/README.md) |
| Mixpanel       | 0.2.0        | `spring-boot-starter-openfeature-mixpanel`   | [README](spring-boot-starter-openfeature-mixpanel/README.md) |
| Multi-Provider | 0.0.3        | `spring-boot-starter-openfeature-multiprovider` | [README](spring-boot-starter-openfeature-multiprovider/README.md) |
| Octopus Deploy | 2.1.0        | `spring-boot-starter-openfeature-octopusdeploy` | [README](spring-boot-starter-openfeature-octopusdeploy/README.md) |
| OFREP          | 0.0.2        | `spring-boot-starter-openfeature-ofrep`      | [README](spring-boot-starter-openfeature-ofrep/README.md) |
| Optimizely     | 1.0.0        | `spring-boot-starter-openfeature-optimizely` | [README](spring-boot-starter-openfeature-optimizely/README.md) |
| Split          | 1.2.2        | `spring-boot-starter-openfeature-split`      | [README](spring-boot-starter-openfeature-split/README.md) |
| Statsig        | 0.2.1        | `spring-boot-starter-openfeature-statsig`    | [README](spring-boot-starter-openfeature-statsig/README.md) |
| Superposition  | 0.118.2      | `spring-boot-starter-openfeature-superposition` | [README](spring-boot-starter-openfeature-superposition/README.md) |
| Unleash        | 0.1.3-alpha  | `spring-boot-starter-openfeature-unleash`    | [README](spring-boot-starter-openfeature-unleash/README.md) |
| VWO            | 1.0.0        | `spring-boot-starter-openfeature-vwo`        | [README](spring-boot-starter-openfeature-vwo/README.md) |

To switch providers, replace the starter dependency and configure the new provider as described in
its README.

## Example Applications

The [`examples/`](examples) directory holds thirty runnable Spring Boot apps: one per provider plus
`unleash-advanced`. They resolve the starters from the snapshot repository, so no root build is
needed.

`unleash-simple` boots on an in-memory fake Unleash provider out of the box; the other
`<provider>-simple` apps boot credential-free with `--example.fake-provider=true`:

```bash
$ cd examples
$ mvn -pl :unleash-simple spring-boot:run
$ curl http://localhost:9998/feature/random-boolean-flag

$ mvn -pl :configcat-simple spring-boot:run -Dspring-boot.run.arguments=--example.fake-provider=true
$ curl http://localhost:9999/feature/random-boolean-flag
```

The app list, ports, endpoints, and native-image builds are documented in
[`examples/README.md`](examples/README.md).

## Build

```bash
$ ./mvnw clean verify
```

The `validate` phase auto-applies Spring Java Format and runs Checkstyle; JaCoCo coverage reports
are produced during `verify`. Test tiers and per-module coverage floors live in
[docs/quality-and-testing.md](docs/quality-and-testing.md).

## Documentation

Design and engineering documents live under [`docs/`](docs):

| Document | Contents |
|----------|----------|
| [architecture.md](docs/architecture.md) | Module map, the provider → `Client` wiring flow, extension points, `@ToggleOnFlag` aspect, health and security integration |
| [provider-starter-contract.md](docs/provider-starter-contract.md) | The shared auto-configuration contract every provider starter honors, per-provider deltas, and the checklist for adding a starter |
| [quality-and-testing.md](docs/quality-and-testing.md) | Test tiers, behavioral contracts, per-module JaCoCo coverage floors, CI posture and known gaps |
| [dependency-management.md](docs/dependency-management.md) | Where versions live, the BOM, the OpenFeature SDK ↔ provider lockstep rule, upgrade policy and blocked pins |
| [backlog.md](docs/backlog.md) | Unimplemented work: the blocked Featurevisor and Hyphen AI starters, the Unleash real-endpoint CI gate |
| [dependency-versions.md](docs/dependency-versions.md) | Generated audit of every plugin and dependency pin against its latest release |

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for bug reports, feature requests, code style, and the pull
request process.

## License

This project is licensed under the [Apache License 2.0](LICENSE.txt).
