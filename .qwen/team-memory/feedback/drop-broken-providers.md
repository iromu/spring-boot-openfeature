---
name: Drop providers that cannot be kept working instead of carrying broken pins
description: User ruling 2027-01-01 (spring-boot-openfeature): "we do not support broken providers". When a provider starter is binary-incompatible or vendor-abandoned and the unblock has no timeline, remove the whole starter (module, example, BOM, docs) rather than holding an ancient pin.
type: feedback
category: important_decision
keywords:
  - "drop broken providers"
  - "vwo starter removed"
  - "provider viability policy"
usage_scenarios:
  - "A provider upgrade is blocked by upstream breakage"
  - "Choosing between holding a pin and removing a starter"
  - "Auditing providers whose vendor abandoned the SDK"
---

The user's ruling on 2027-01-01, after the VWO saga (provider 1.0.0 abandoned upstream since
Jul 2024, SDK only viable at pre-Wingify-refactor 1.8.1, dependabot repeatedly re-breaking the
pin past documented blocks): **"if vwo is problematic, drop it. we do not support broken
providers."** The VWO starter and its example were removed in full.

**Why:** a starter that can only run on an abandoned dependency version is a latent runtime
failure (the VWO case: any SDK >= 1.65.0 makes every evaluation throw NoSuchMethodError, and CI
cannot see it because the tests mock the vendor class). Carrying it burns audit cycles and
dependabot attention for a provider that cannot be kept healthy.

**How to apply:** when a blocked pin's unblock depends on vendor movement with no timeline, or
the vendor class is mocked so tightly that CI is blind to linkage, propose removal instead of
another hold. Removal checklist (all spots a starter touches): module directory, example app
directory, root pom `<module>` + version properties, BOM dependencyManagement entries, root
README provider table row + provider/app counts, AGENTS.md provider list + counts, NOTICE
attribution block, docs/dependency-management.md (vendor lists, inventory counts, blocked-pins
row), docs/provider-starter-contract.md (scope count + delta row), docs/quality-and-testing.md
coverage-floor table, and the four .wiki pages that enumerate providers. Then regenerate
docs/dependency-versions.md so the audit stops listing the removed coordinates.
