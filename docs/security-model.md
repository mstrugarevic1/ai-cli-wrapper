# Security Model

This project is a local guardrail for AI coding CLIs. It is not a security
boundary.

## What Preflight Checks

Each wrapper runs the same preflight before starting the selected CLI:

- verifies the selected CLI and `git` are installed
- requires the current directory to be inside a Git repository
- verifies `gitleaks` is installed, or offers `brew install gitleaks`
- prints the current directory
- prints `git status --short`
- warns when `.gitleaks.toml` or `.gitleaksignore` exists in the repository root
- runs `gitleaks dir` against the repository root
- runs `gitleaks git` against the repository root

The repository root is resolved with:

```zsh
git rev-parse --show-toplevel
```

So running a wrapper from a subdirectory still scans the whole repository.

## Gitleaks Configuration

Both scans pass `--config` with Gitleaks' default rules, so a `.gitleaks.toml`
in the repository is ignored. Otherwise an AI tool with write access could add
an allowlist and hide secrets from the next scan.

Gitleaks always reads `.gitleaksignore` from the scanned directory and there is
no flag to turn that off, so the wrapper only warns when the file exists. Use
`.gitleaksignore` for reviewed false positives and check changes to it.

## Non-Git Directories

The wrapper refuses to start outside a Git repository, because AI edits there
cannot be undone with Git. To run in a throwaway or temporary directory anyway:

```zsh
AI_SAFE_ALLOW_NO_GIT=1 codex-safe
```

This still runs the `gitleaks dir` working directory scan, but skips `git status`
and the `gitleaks git` history scan (there is no history to scan).

## Findings And Overrides

Gitleaks exits with code `3` when it finds secrets. The wrapper blocks startup in
that case.

Override only after reviewing the findings:

```zsh
AGY_SAFE_ALLOW_RISK=1 agy-safe
GEMINI_SAFE_ALLOW_RISK=1 gemini-safe
CODEX_SAFE_ALLOW_RISK=1 codex-safe
CLAUDE_SAFE_ALLOW_RISK=1 claude-safe
```

Other Gitleaks failures still stop the wrapper.

## Dangerous Flags

The wrappers refuse arguments that turn off the sandbox or permission checks:
`--dangerously-*`, `--allow-dangerously-*`, `--yolo`, and any argument
containing `bypassPermissions` or `danger-full-access`. To pass one anyway:

```zsh
AI_SAFE_ALLOW_DANGEROUS_FLAGS=1 codex-safe --dangerously-bypass-approvals-and-sandbox
```

## CLI Launch Modes

Antigravity:

```zsh
agy --sandbox
```

Codex:

```zsh
codex --sandbox workspace-write
```

Claude:

```zsh
claude --permission-mode default
```

Claude sandbox mode is opt-in. Claude has no `--sandbox` flag; the wrapper
enables the sandbox through `--settings`:

```zsh
CLAUDE_SAFE_SANDBOX=1 claude-safe
# runs: claude --settings '{"sandbox":{"enabled":true,"allowUnsandboxedCommands":false,"failIfUnavailable":true}}' --permission-mode default
```

With `failIfUnavailable`, Claude refuses to start if the sandbox cannot be set
up. The sandbox covers Bash commands; Claude's Read tool is controlled by
permission rules, not the sandbox.

If the installed Claude CLI does not list `--settings`, startup is blocked
unless this is set:

```zsh
CLAUDE_SAFE_ALLOW_UNSANDBOXED=1
```

## Limits

Gitleaks can miss secrets and can report false positives. CLI sandbox behavior
depends on the installed CLI version.

Do not run AI coding tools inside repositories that contain real secrets.
