---
type: Service
id: https://w3id.org/lmodel/kev-catalog/knowledge/workflows/knowledge-librarian
title: Knowledge Librarian (knowledge-librarian.yaml)
description: "The Knowledge Librarian workflow, `.github/workflows/knowledge-librarian.yaml`: daily at 05:17 UTC, gated to one weekday per repository (`KNOWLEDGE_LIBRARIAN_DAY`, or the repository's numeric ID) once `KNOWLEDGE_LIBRARIAN_ENABLED` is `true`, it runs the ktl-librarian skill with no write token, applies the resulting patch on a clean runner, and opens a pull request a person reviews."
genre: reference
resource: .github/workflows/knowledge-librarian.yaml
sources:
  - id: knowledge-librarian.yaml
    resource: .github/workflows/knowledge-librarian.yaml
    title: the header comment, the on key and the jobs
generated:
  by: process:ktl-librarian
  at: "2026-12-28T14:24:25Z"
status: draft
---

# Knowledge Librarian (knowledge-librarian.yaml)

`.github/workflows/knowledge-librarian.yaml` runs daily at 05:17 UTC and by hand, once `KNOWLEDGE_LIBRARIAN_ENABLED` is `true`. A scheduled run goes ahead only on the one weekday `KNOWLEDGE_LIBRARIAN_DAY` names, or else the one the repository's numeric ID picks; a run a person starts goes ahead on any day. Six jobs run in turn. `earlier` reads what became of this workflow's earlier pull requests, under a token that can only read pull requests. `refresh` runs the agent under a read-only token with no git credentials on disk, installing the ktl-librarian skill fresh from the `ktl` package `.lokf/pyproject.toml` pins and `.lokf/uv.lock` holds by hash, and hands on the patch file it wrote. `apply`, on a runner the agent never shared, applies that patch with the default branch's pen and toolkit, validates the result and checks the conventions. `publish` and `keep` alone hold a write token: `publish` checks the patch stays inside the bundle, adds no `human:` confirmation and touches no person's record, then pushes the branch and opens the review pull request; `keep` commits the run record to the `knowledge-run-records` branch. `record` writes that run record from what the other jobs reported.[^knowledge-librarian.yaml]

[^knowledge-librarian.yaml]: .github/workflows/knowledge-librarian.yaml, the header comment, the on key and the jobs
