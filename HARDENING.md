<!-- markdownlint-disable -->

# Hardening Report: w9jds--firebase-action/v15.39.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **w9jds--firebase-action/v15.39.0** was hardened automatically. 1 finding(s) were identified and resolved across 2 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action's runs.image points to a mutable tag instead of an immutable sha256 digest: `image: "docker://w9jds/firebase-action:v15.39.0"`. Anyone who can push to that tag can change the image this action runs. Pin it to a digest, e.g. `docker://w9jds/firebase-action@sha256:<digest> # v15.39.0`.

Locations:

- `action.yaml:15`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses

**Notes:**

Pinned runs.image in action.yaml to docker://w9jds/firebase-action:v15.39.0@sha256:09782724c1f72ce25b6fadb340ef78354392d1ecc3161ad65a9413928c2de660. The docker:// scheme and the tag are kept in the reference, and the digest came from a registry lookup.

### Iteration 2

**Fixes applied:** script-injection

**Notes:**

In entrypoint.sh I replaced `sh -c "firebase $*"` with `firebase "$@"`. The arguments now go to firebase as separate words, so no shell reads them a second time and `;`, `|`, backticks or `$(...)` in `args` can no longer run as commands. The script's bash shebang and the rest of the file are unchanged.

Two things to check:
1. Nothing was run or tested.
2. As far as I can tell, action.yaml uses the prebuilt image `docker://w9jds/firebase-action:v15.39.0@sha256:...`, which already contains upstream's copy of entrypoint.sh. If so, this fix only takes effect once the image is built from this Dockerfile and action.yaml points at that image. I did not check what is actually inside the prebuilt image.

Behaviour change: anyone who put shell syntax in `args` (for example `deploy && echo done`) will now have those characters passed to firebase as plain text instead of run by a shell. Arguments in quotes now stay as one word, which upstream's re-split did not do.

I did not touch `firebase functions:config:set $CONFIG_VALUES`. It is unquoted, so it gets split into words and treated as filename patterns, but nothing in it is run as a command. That matches upstream.

