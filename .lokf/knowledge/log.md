# Change Log

## 2026-12-28

* **Changed**: the workflow now runs daily, gated to one weekday per repository, with six jobs (earlier, refresh, apply, publish, record, keep) in place of the three the concept named; the skill installs from `.lokf/pyproject.toml`'s pin, not a `TRUST_LADDER_SKILLS_REF` variable.
* **Changed**: the schedule runs at 06:17 UTC, not 06:00; `validate` also checks the run records, and the concept now names the `attestation` job that pauses an unbacked `human:` confirmation for a reviewer.
* **Changed**: the workflow now also attaches an evidence table of each concept's `generated` and `verified` records beside the schema copy, the bundle zip and the Copilot skill zip.
* **Changed**: the sync runs daily, not weekly, now has four jobs (earlier, sync, lock, publish) in place of the one the concept named, and holds a workflow-file change as an artifact for a person to apply rather than waiting on a `KNOWLEDGE_SYNC_REVIEW_ENVIRONMENT`, which the workflow no longer names.
* **Changed**: `SECURITY.md` now names two release assets, not three, and `.github/dependabot.yml` holds three uv ecosystems and one npm ecosystem, not two of each.

## 2026-11-15

* **Changed**: sources and text follow the move of `.github/release` to `.release`.
* **Changed**: The concepts that state the project's Python floor or its test matrix say 3.11, since the project no longer supports Python 3.10.
* **Changed**: The documentation site says how the Hugo build that replaced the Astro one builds and checks the site, and names only the redirects `site.toml` holds.
* **Changed**: The concepts that cite the knowledge website describe the Hugo site that replaced the Astro one, set by `website/site.toml`.

## 2026-11-06

* **Changed**: `lokf.yaml` and `kev-catalog.yaml` moved into `.lokf/schema/`, where KTL v0.62.0 keeps a sidecar's schema files, and the concepts that name them follow.

## 2026-11-04

* **Changed**: lmodel/cve's neighbour copy is its v0.1.0 release asset.

## 2026-11-03

* **Prose**: reworded 15 concept bodies in plain English. No fact, link, number or frontmatter changed.
* **Added**: kev-catalog LinkML schema.
* **Added**: The pinned KEV catalogue release.
* **Added**: The entry for CVE-2021-44228.
* **Added**: Generated artefacts.
* **Added**: Example data.
* **Added**: Upstream copies.
* **Added**: Neighbours' adapt copies.
* **Added**: CISA's KEV JSON schema.
* **Added**: cisagov/kev-data.
* **Added**: Binding Operational Directive 26-04.
* **Added**: Known Exploited Vulnerabilities (KEV).
* **Added**: Adapt copy.
* **Added**: Forensic triage (forensicTriage).
* **Added**: Keys, edition and departures.
* **Added**: Mappings and how each kind was chosen.
* **Added**: Regenerate and test after a schema change.
* **Added**: Validate a KEV file.
* **Added**: Move the upstream pins.
* **Added**: Release a version.
* **Added**: Security policy.
* **Added**: AI covenant.
* **Added**: Licence and attribution.
* **Added**: Documentation site.
* **Added**: Build and test (main.yaml).
* **Added**: Lint and docs (lint-and-docs.yaml).
* **Added**: Upstream watch (upstream-watch.yaml).
* **Added**: Semantic release (semantic-release.yml).
* **Added**: Knowledge website (knowledge-website.yaml).
* **Added**: Knowledge Librarian (knowledge-librarian.yaml).
* **Added**: Knowledge Registrar (knowledge-registrar.yaml).
* **Added**: Knowledge Release (knowledge-release.yaml).
* **Added**: Knowledge sync (knowledge-sync.yaml).
* **Added**: Knowledge sources map.
* **Removal**: the sidecar's two example services, now that real concepts stand in their place.
* **Removal**: the second of the two example services.
* **Initialization**: Scaffolded the LOKF bundle for kev-catalog with placeholder
  services. Real concepts to follow.
