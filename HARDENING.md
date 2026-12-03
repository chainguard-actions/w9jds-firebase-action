<!-- markdownlint-disable -->

# Hardening Report: w9jds--firebase-action/v15.36.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **w9jds--firebase-action/v15.36.0** was hardened automatically. 3 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

Docker action image uses a mutable tag instead of a SHA digest: `image: "docker://w9jds/firebase-action:v15.36.0"`. Pin it to `@sha256:<digest>`.

Locations:

- `action.yaml:15`

### script-injection (severity: high)

The container entrypoint script passes its arguments (the action's workflow-supplied `args`) to a shell for evaluation: `sh -c "firebase $*"`. Shell metacharacters in the args (;, |, &, $(...), backticks) are run as commands. Run firebase directly instead: `firebase "$@"`.

Locations:

- `entrypoint.sh:37`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yaml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yaml b/action.yaml
index 7ba26be..50d8bc4 100644
--- a/action.yaml
+++ b/action.yaml
@@ -12,4 +12,4 @@ outputs:
 
 runs:
   using: "docker"
-  image: "docker://w9jds/firebase-action:v15.36.0"
+  image: "docker://w9jds/firebase-action:v15.36.0@sha256:c3b2a4b33acd85340750e0dc28eb7c1ad15b79c6beb4462d740fc5660149f68d"

```

Locations:

- `action.yaml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, script-injection, prior-fix

**Notes:**

Pinned the runs.image tag to its digest and kept the docker:// scheme and the tag inline: docker://w9jds/firebase-action:v15.36.0@sha256:c3b2a4b3... I looked the digest up and it matches the previous harden's. In entrypoint.sh I replaced `sh -c "firebase $*"` with `firebase "$@"`. The runner already splits the args into separate words before the container starts, so they no longer go through a second shell that would run them. Two caveats. First, action.yaml uses the prebuilt image, so the entrypoint.sh change only applies when the image is built from this repo's Dockerfile; the pinned image still runs upstream's baked-in entrypoint. Second, args that relied on that second shell will now reach firebase as literal text: `$VAR` or `$(...)` written inside args won't expand, and single quotes won't group words.

