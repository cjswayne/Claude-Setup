# Paths in Commands Charles Runs

Charles often pastes commands into Git Bash (MINGW64) on JadePuma-XPS, not PowerShell. Git Bash strips unquoted backslashes, so `cd C:\Users\cjswa\...` becomes `C:Userscjswa...` and fails. A failed `cd` then runs the next command in the wrong folder.

## Required

1. Write Windows paths with forward slashes and in double quotes: `"C:/Users/cjswa/Documents/jadepuma/apps/..."`. This works in Git Bash, PowerShell and cmd.
2. Prefer one self-contained command over `cd` plus a command. Pass the folder as a flag (`--path "C:/..."`, `-C "C:/..."`) so a wrong directory can't silently change what runs.
3. If a `cd` is unavoidable, join it so the second command only runs when it succeeds: `cd "C:/..." && <command>`.
4. Never give backslash paths in a command meant to be pasted, unless the command is PowerShell-only and you say so.

## Example

```text
BAD
cd C:\Users\cjswa\Documents\jadepuma\apps\pr-qa\job\stage
shopify theme push --path . ...

GOOD
shopify theme push --path "C:/Users/cjswa/Documents/jadepuma/apps/pr-qa/job/stage" ...
```
