<!-- markdownlint-disable -->

# Hardening Report: w9jds--firebase-action/v15.37.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **w9jds--firebase-action/v15.37.0** was hardened automatically. 4 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

Docker action runs.image uses a mutable tag rather than a SHA digest: `image: "docker://w9jds/firebase-action:v15.37.0"`. Pin to an immutable digest, e.g. docker://w9jds/firebase-action@sha256:<digest> # v15.37.0.

Locations:

- `action.yaml:15`

### script-injection (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The action's entrypoint script runs its arguments through a shell: `sh -c "firebase $*"`. The workflow-supplied args (with: args) are joined into one string and parsed by sh. Shell metacharacters in them (;, |, &, $(...), backticks) are executed. Run the command directly with `firebase "$@"` instead.

Locations:

- `entrypoint.sh:37`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yaml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yaml b/action.yaml
index eeb613a..8eb4ff8 100644
--- a/action.yaml
+++ b/action.yaml
@@ -12,4 +12,4 @@ outputs:
 
 runs:
   using: "docker"
-  image: "docker://w9jds/firebase-action:v15.37.0"
+  image: "docker://w9jds/firebase-action:v15.37.0@sha256:78ba86bede683fa0aa6bcbfdef52e705b90b42c142e1f45dd8dcb106875ecee5"

```

Locations:

- `action.yaml`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed entrypoint.sh without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/entrypoint.sh b/entrypoint.sh
index 20249e5..d586017 100755
--- a/entrypoint.sh
+++ b/entrypoint.sh
@@ -34,7 +34,7 @@ if [ -n "$CONFIG_VALUES" ]; then
     firebase functions:config:set $CONFIG_VALUES
 fi
 
-sh -c "firebase $*"
+firebase "$@"
 
 # response=$(firebase $*)
 

```

Locations:

- `entrypoint.sh`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, script-injection, prior-fix

**Notes:**

Pinned runs.image to docker://w9jds/firebase-action:v15.37.0@sha256:78ba86bede683fa0aa6bcbfdef52e705b90b42c142e1f45dd8dcb106875ecee5, keeping the docker:// scheme and the tag. I got the digest from the registry and it matches the previous harden. In entrypoint.sh I replaced sh -c "firebase $*" with firebase "$@". The runner already splits with: args into separate arguments before the container starts, so this keeps the argument list but stops sh from running any shell characters in it. Nothing was tested. The action runs the prebuilt image rather than this repo's Dockerfile, so the entrypoint.sh fix only takes effect if the image is rebuilt from this source. Both changes match the previous harden's patches.

