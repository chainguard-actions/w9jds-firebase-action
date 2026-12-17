<!-- markdownlint-disable -->

# Hardening Report: w9jds--firebase-action/v16.0.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **w9jds--firebase-action/v16.0.0** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yaml is a Docker action whose runs.image points to a mutable tag instead of a SHA digest: `image: "docker://w9jds/firebase-action:v16.0.0"`. Pin it to a digest, e.g. `docker://w9jds/firebase-action@sha256:<digest> # v16.0.0`.

Locations:

- `action.yaml:15`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses

**Notes:**

Pinned runs.image in action.yaml to docker://w9jds/firebase-action:v16.0.0@sha256:a953fee81cb178b0d235b93801fd8b4b0e5970e390e44f8eb2a526c0434dd827 (digest resolved via registry lookup), keeping docker:// scheme and tag inline.

