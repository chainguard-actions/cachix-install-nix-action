<!-- markdownlint-disable -->

# Hardening Report: cachix--install-nix-action/v32.1.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **cachix--install-nix-action/v32.1.1** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

install-nix.sh, which action.yml's composite step runs, writes the user-supplied input `nix_path` (passed in as env INPUT_NIX_PATH) to $GITHUB_ENV without removing newlines first: `echo "NIX_PATH=${INPUT_NIX_PATH}" >>"$GITHUB_ENV"`. If the value contains a newline, the caller can add any extra environment variable for later steps, such as LD_PRELOAD, BASH_ENV or NODE_OPTIONS. Fix: sanitize the value first with `safe=$(printf '%s' "$INPUT_NIX_PATH" | tr -d '\n\r')` and write "$safe" instead.

Locations:

- `install-nix.sh:161`

### github-env-injection (severity: high)

install-nix.sh reads NIX_STATE_HOME, an env var inherited from the calling workflow, and builds NIX_LINK from it (`NIX_LINK="$NIX_STATE_HOME/profile"`, line 180). It then writes NIX_LINK without sanitizing it to $GITHUB_ENV (`echo "NIX_PROFILES=/nix/var/nix/profiles/default $NIX_LINK" >>"$GITHUB_ENV"`, line 186; `echo "NIX_SSL_CERT_FILE=$NIX_LINK/etc/ssl/certs/ca-bundle.crt" >>"$GITHUB_ENV"`, line 204) and to $GITHUB_PATH (`echo "$NIX_LINK/bin" >>"$GITHUB_PATH"`, line 214). A newline in NIX_STATE_HOME would add extra env variables or PATH entries for later steps. The inherited RUNNER_TEMP is also written without sanitizing (`echo "TMPDIR=${RUNNER_TEMP}" >>"$GITHUB_ENV"`, line 167). Fix: run each value through `printf '%s' ... | tr -d '\n\r'` before writing it.

Locations:

- `install-nix.sh:186`
- `install-nix.sh:204`
- `install-nix.sh:214`
- `install-nix.sh:167`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection

**Notes:**

I fixed both github-env-injection findings in install-nix.sh by removing newlines (printf '%s' ... | tr -d '\n\r') before anything is written to GITHUB_ENV or GITHUB_PATH. That covers three values: INPUT_NIX_PATH (written as NIX_PATH), RUNNER_TEMP (written as TMPDIR), and NIX_LINK. NIX_LINK is cleaned once, right after it is built from NIX_STATE_HOME or HOME. That one change protects all three places that write it: NIX_PROFILES, NIX_SSL_CERT_FILE and the PATH entry. The script already starts with 'set -euo pipefail', so a failure inside these command substitutions still stops it. A value with no newlines is written exactly as before. I haven't run the script or the action's tests.

