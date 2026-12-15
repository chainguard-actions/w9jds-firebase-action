<!-- markdownlint-disable -->

# Hardening Report: w9jds--firebase-action/v15.40.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **w9jds--firebase-action/v15.40.0** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action image is referenced by a tag that can be changed, not by a SHA digest: `image: "docker://w9jds/firebase-action:v15.40.0"`. Whoever controls that tag can point it at a different image without anyone noticing. Pin it to a digest instead, e.g. `docker://w9jds/firebase-action@sha256:<digest> # v15.40.0`.

Locations:

- `action.yaml:15`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses

**Notes:**

Pinned runs.image in action.yaml to docker://w9jds/firebase-action:v15.40.0@sha256:b0e8ffd913e417f846b2db7a24813f4b5f2978707540e6146ee15934d865df00, keeping the docker:// scheme and inline tag.

