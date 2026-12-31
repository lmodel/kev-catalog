---
type: Service
id: https://w3id.org/lmodel/kev-catalog/knowledge/workflows/knowledge-sync
title: Knowledge sync (knowledge-sync.yaml)
description: "The Knowledge sync workflow, `.github/workflows/knowledge-sync.yaml`: every day at 04:10 UTC it copies the sidecar files from KTL's newest release when the `ktl` pin is behind, holds any workflow-file change for a person to apply by hand, and opens one pull request."
genre: reference
resource: .github/workflows/knowledge-sync.yaml
references:
  - https://w3id.org/lmodel/kev-catalog/knowledge/workflows/knowledge-librarian
sources:
  - id: knowledge-sync.yaml
    resource: .github/workflows/knowledge-sync.yaml
    title: the header comment, the on key and the jobs
generated:
  by: process:ktl-librarian
  at: "2026-12-28T14:24:25Z"
status: draft
---

# Knowledge sync (knowledge-sync.yaml)

`.github/workflows/knowledge-sync.yaml` runs every day at 04:10 UTC and by hand. It reads the `ktl` pin in `.lokf/pyproject.toml` and asks this host's package index for the newest release, and when the pin is behind it copies the release's manifest and templates into the host. Four jobs run in turn. `earlier` reads the pin, the newest release and the state of this workflow's branch and last pull request. `sync` runs the sync under a read-only token with no git credentials on disk, and hands the change on as a patch artifact with its SHA-256. `lock` checks that patch with the default branch's copy of the script and has uv resolve the lock again from the index. `publish`, which alone holds a write token, applies the checked patch, writes the pull request's body from it, and opens or refreshes one pull request from this workflow's own branch, `knowledge-sync`. A workflow file a release changed is held, not pushed: it is attached to the run as `knowledge-sync-workflows` for a person to apply by hand, since a pushed branch could otherwise carry a workflow the release wrote.[^knowledge-sync.yaml]

[^knowledge-sync.yaml]: .github/workflows/knowledge-sync.yaml, the header comment, the on key and the jobs
