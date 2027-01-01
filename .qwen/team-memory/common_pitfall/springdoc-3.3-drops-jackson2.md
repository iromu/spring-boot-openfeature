---
name: springdoc-openapi 3.3.x dropped Jackson 2; Boot 4 code must use tools.jackson
description: springdoc-openapi-starter-common moved off com.fasterxml jackson-databind onto tools.jackson in 3.3.x; in-tree code importing the Jackson 2 ObjectMapper breaks at compile time. Use tools.jackson.databind.ObjectMapper, the mapper Boot 4.2 manages.
type: project
category: common_pitfall
keywords:
  - "springdoc-openapi 3.3.1"
  - "jackson 2 removed"
  - "tools.jackson.databind"
  - "MockedUnleashApiServer"
usage_scenarios:
  - "Bumping springdoc-openapi in the examples reactor"
  - "An example importing com.fasterxml types fails to compile"
  - "Wiring an ObjectMapper into a Boot 4 webflux example"
---

springdoc-openapi 3.3.x removed `com.fasterxml.jackson.core:jackson-databind` (Jackson 2) from
`springdoc-openapi-starter-common`'s dependency graph and completed the move to Jackson 3
(`tools.jackson.core:jackson-databind`). Verified 2027-01-01 with an isolated dependency:tree
diff (3.2.0 vs 3.3.1 on the same Boot 4.2.1 webflux baseline).

**Why:** webflux starters do not bring Jackson themselves; examples relied on springdoc dragging
Jackson 2 in transitively. `examples/unleash-advanced`'s `MockedUnleashApiServer` imported
`com.fasterxml.jackson.databind.ObjectMapper` and broke at compile time when the springdoc pin
moved 3.2.0 -> 3.3.1 (tier 1 upgrade branch `feature/dependency-upgrades-tier1`, commit 88ae253).
This is the dependency-management policy's "in-tree consumer built against a symbol absent from a
transitively-upgraded major" case; the compliant fix was "remove the incompatibility first", not
holding the bump.

**How to apply:** in this repo (and any Boot 4 app), import `tools.jackson.databind.ObjectMapper`
for directly-used JSON mappers; Boot 4.2's auto-configuration provides that bean and springdoc
3.3.x ships it. Jackson 3 keeps `readValue`/`writeValueAsString` under the same names, and its
exceptions are unchecked, so `@SneakyThrows` call sites survive the swap. If a future springdoc or
Jackson bump ever re-introduces a Jackson 2 symbol removal, prefer adapting the code over holding
the pin, and record the blocked-pins entry only if adaptation is genuinely out of scope.
