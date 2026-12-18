<!-- markdownlint-disable -->

# Hardening Report: w9jds--firebase-action/v16.0.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **w9jds--firebase-action/v16.0.1** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yaml runs.image points to a mutable tag instead of a SHA digest: `image: "docker://w9jds/firebase-action:v16.0.1"`. Whoever controls that tag can change the image the action runs. Pin it to a digest, e.g. `docker://w9jds/firebase-action@sha256:<digest> # v16.0.1`.

Locations:

- `action.yaml:15`

### script-injection (severity: high)

The Docker entrypoint script passes its arguments to a shell through `sh -c "firebase $*"`. The arguments come from the calling workflow's `args`, which may contain expressions such as github.event.* or inputs. A shell parses the joined string, so any metacharacters in the arguments (`;`, `|`, `&`, `$(...)`, backticks) run as commands. Call `firebase "$@"` directly instead.

Locations:

- `entrypoint.sh:37`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, script-injection

**Notes:**

I fixed both findings.

1. unpinned-uses: in action.yaml, I pinned runs.image to docker://w9jds/firebase-action:v16.0.1@sha256:e6fa56b12b3a796bf00cec045f23a396a7ab4d5e2d1a9230870afac278be52fd. The docker:// scheme and the tag stay in place. The digest came from the registry lookup.

2. script-injection: in entrypoint.sh, I replaced sh -c "firebase $*" with firebase "$@". The runner's args now reach firebase as separate arguments, and no shell re-reads them. One side effect: shell syntax written in args, such as chaining another command with &&, no longer runs.

The action runs the prebuilt published image, which has its own copy of entrypoint.sh. So the entrypoint.sh fix only takes effect where that script is built from this repo's Dockerfile. I kept upstream's choice of the prebuilt image rather than switching the action to build from the Dockerfile.

