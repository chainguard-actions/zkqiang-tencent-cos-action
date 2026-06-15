<!-- markdownlint-disable -->

# Hardening Report: zkqiang--tencent-cos-action/v0.1.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `d636be7e43ef829af6e853da6b3c7566db9f72fe`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `1`

Action **zkqiang--tencent-cos-action/v0.1.0** was hardened automatically. 0 finding(s) were identified and resolved across 1 iteration(s).

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection

**Notes:**

Fixed all unquoted shell variable expansions in entrypoint.sh:
1. Line 29: Added double-quotes around all four credential variables ($INPUT_SECRET_ID, $INPUT_SECRET_KEY, $INPUT_BUCKET, $INPUT_REGION) in the coscmd config call.
2. Line 32: Replaced unquoted word-splitting `arrARGS=($INPUT_ARGS)` with `IFS="&&" read -ra arrARGS <<< "$INPUT_ARGS"` to safely split on the && delimiter without allowing shell metacharacter injection.
3. Line 34: Changed `for each in ${arrARGS[@]}` to `for each in "${arrARGS[@]}"` to properly quote the array expansion.
4. Line 36: Changed `echo ${each}` to `echo "$each"` to quote the variable.
5. Line 38: Replaced unquoted `coscmd $each` with `IFS=" " read -ra cmd <<< "$each"; coscmd "${cmd[@]}"` to safely split the command string into an array and pass arguments quoted to coscmd, preventing shell metacharacter injection while preserving multi-argument command support.

