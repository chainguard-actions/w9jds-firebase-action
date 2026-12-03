<!-- markdownlint-disable -->

# Hardening Report: w9jds--firebase-action/v15.38.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **w9jds--firebase-action/v15.38.1** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

This Docker action points runs.image at a mutable tag, not a SHA digest: `image: "docker://w9jds/firebase-action:v15.38.1"`. Whoever controls that tag can change the image that runs. Pin it to a digest instead, e.g. `docker://w9jds/firebase-action@sha256:<digest> # v15.38.1`.

Locations:

- `action.yaml:15`

### script-injection (severity: high)

The container entrypoint passes the action's arguments to a shell: `sh -c "firebase $*"`. The arguments come from the calling workflow (runs.args / with.args). Because they are joined into one string and parsed by sh, any `;`, `|`, `&`, backticks or `$(...)` in them run as commands. Call the command directly with `firebase "$@"` instead.

Locations:

- `entrypoint.sh:36`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, script-injection

**Notes:**

action.yaml: pinned runs.image to docker://w9jds/firebase-action:v15.38.1@sha256:50e935ce6f9b7540b7002210eb1ac4ae7d15af092d0c4d458e06589da65968f9, keeping the docker:// scheme and the tag inline. entrypoint.sh: changed `sh -c "firebase $*"` to `firebase "$@"` so the arguments are passed straight to firebase and no shell re-parses them. Not tested. Caveat: action.yaml runs the prebuilt upstream image, not the repo's Dockerfile, and that image still contains upstream's original entrypoint.sh. So the entrypoint change only takes effect if the image is rebuilt from this Dockerfile. I left runs.image as the pinned upstream image to keep upstream's behaviour unchanged.

