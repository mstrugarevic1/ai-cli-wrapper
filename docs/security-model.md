# Security Model

A local check before an AI CLI starts. Not a security boundary.

## Preflight

1. Checks that `git`, the CLI, and `gitleaks` are installed.
2. Resolves the repository root with `git rev-parse --show-toplevel`, so a
   subdirectory still scans the whole repository.
3. Prints the directory and `git status --short`.
4. Warns if `.gitleaks.toml` or `.gitleaksignore` exists in the root.
5. Runs `gitleaks dir` and `gitleaks git` on the root.

## Gitleaks Config

Both scans use `--config` with the default Gitleaks rules. A `.gitleaks.toml`
in the repository is ignored, because an AI tool could write an allowlist into
it.

Gitleaks always reads `.gitleaksignore` from the scanned directory, so the
wrapper can only warn about it. Keep reviewed false positives there and check
changes to it.

## Overrides

| Variable | Effect |
| --- | --- |
| `AGY_SAFE_ALLOW_RISK=1`, `GEMINI_SAFE_ALLOW_RISK=1`, `CODEX_SAFE_ALLOW_RISK=1`, `CLAUDE_SAFE_ALLOW_RISK=1` | Start despite findings (Gitleaks exit code 3). Other Gitleaks errors still block. |
| `AI_SAFE_ALLOW_NO_GIT=1` | Run outside Git. Only `gitleaks dir` runs; edits cannot be undone with Git. |
| `AI_SAFE_ALLOW_DANGEROUS_FLAGS=1` | Allow `--dangerously-*`, `--allow-dangerously-*`, `--yolo`, and arguments containing `bypassPermissions` or `danger-full-access`. |
| `CLAUDE_SAFE_ALLOW_UNSANDBOXED=1` | Start Claude without a sandbox when `CLAUDE_SAFE_SANDBOX=1` is set but the CLI has no `--settings`. |

The dangerous-flag check also matches prompt text that contains those strings.

## Launch Modes

```zsh
agy --sandbox
codex --sandbox workspace-write
claude --permission-mode default
```

`CLAUDE_SAFE_SANDBOX=1` adds:

```zsh
--settings '{"sandbox":{"enabled":true,"allowUnsandboxedCommands":false,"failIfUnavailable":true}}'
```

Claude then refuses to start if the sandbox cannot be set up. The sandbox
covers Bash commands only; the Read tool is controlled by permission rules.
