<!-- markdownlint-disable -->

# Hardening Report: w9jds--firebase-action/v15.35.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **w9jds--firebase-action/v15.35.0** was hardened automatically. 3 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yaml is a Docker action whose runs.image uses a mutable tag instead of a SHA digest: `image: "docker://w9jds/firebase-action:v15.35.0"`. Pin it to an immutable digest, e.g. `docker://w9jds/firebase-action@sha256:<digest> # v15.35.0`.

Locations:

- `action.yaml:15`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yaml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yaml b/action.yaml
index 9c144a0..616d220 100644
--- a/action.yaml
+++ b/action.yaml
@@ -12,4 +12,4 @@ outputs:
 
 runs:
   using: "docker"
-  image: "docker://w9jds/firebase-action:v15.35.0"
+  image: "docker://w9jds/firebase-action:v15.35.0@sha256:289d4f224e4d31ce71b57eed0d7cd010031bc9b948d841d5a6838b6697a1f153"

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

**Fixes applied:** unpinned-uses, prior-fix

**Notes:**

Pinned runs.image to digest docker://w9jds/firebase-action:v15.35.0@sha256:289d4f22... (tag and docker:// scheme kept). Re-applied the previous entrypoint.sh fix: replaced sh -c "firebase $*" with firebase "$@" (bash shebang), so arguments are no longer re-evaluated by a shell.

