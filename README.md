# AI CLI Wrapper

[![checks](https://github.com/mstrugarevic1/ai-cli-wrapper/actions/workflows/checks.yml/badge.svg?branch=main&event=push)](https://github.com/mstrugarevic1/ai-cli-wrapper/actions/workflows/checks.yml)

Shell wrappers that scan a Git repository for secrets with Gitleaks before
starting `agy`, `codex`, or `claude`. If Gitleaks finds something, the CLI does
not start.

![Mock codex-safe startup output](assets/codex-safe-startup.png)

Commands: `agy-safe`, `codex-safe`, `claude-safe`, and `gemini-safe` (legacy
alias for `agy-safe`).

## Install

Requires `zsh` or `bash`, `git`, `gitleaks` (offered via Homebrew if missing),
and the AI CLI you use.

```zsh
git clone https://github.com/mstrugarevic1/ai-cli-wrapper.git ~/.config/ai-cli-wrapper-source
cd ~/.config/ai-cli-wrapper-source
./install.sh            # or: ./install.sh zsh|bash|both
source ~/.zshrc
```

The installer copies `scripts/ai-safe.sh` to `~/.config/ai-cli-wrapper/scripts/`
and adds `source ~/.config/ai-cli-wrapper/scripts/ai-safe.sh` to the rc file,
with a backup at `<rc>.ai-cli-wrapper.backup`.

## Use

Run from inside the repository:

```zsh
codex-safe "Fix failing tests"
claude-safe
```

Before the CLI starts, the wrapper:

- requires a Git repository (override: `AI_SAFE_ALLOW_NO_GIT=1`)
- prints the directory and `git status --short`
- scans the working tree and Git history with Gitleaks and blocks on findings
- refuses flags that disable the CLI sandbox or permission checks

Overrides and launch modes: [docs/security-model.md](docs/security-model.md)

## Update

```zsh
cd ~/.config/ai-cli-wrapper-source
make update             # then ./install.sh both if you use both shells
```

## Uninstall

Remove the `source` line from `~/.zshrc` or `~/.bashrc`, then:

```zsh
rm -rf ~/.config/ai-cli-wrapper
```

## Disclaimer

Use at your own risk. This is not a security boundary: Gitleaks can miss
secrets, and sandbox behavior depends on the installed CLI version. Do not run
AI coding tools in repositories that contain real secrets.
