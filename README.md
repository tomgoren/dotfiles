# dotfiles

Personal configuration for shell, editor, and tooling on macOS.

## Current Workflow

This repo uses `chezmoi` as the distribution mechanism. The source state is in `chezmoi/`.

## What is managed

- `~/.zshrc`
- `~/.gitconfig`
- `~/.markdownlint-cli2.jsonc`
- `~/.Brewfile`
- `~/.config/ghostty/config`
- `~/.config/opencode/opencode.jsonc`
- `~/.config/opencode/opencode.pro.jsonc`
- `~/.config/opencode/cli.json`
- `~/.config/opencode/opencode-config-review.md`
- `~/.config/opencode/commands/opencode-review.md`
- `~/.config/mise/config.toml`
- `~/.local/bin/opencode-mode`
- `~/.config/zsh/functions/extra_shell_functions.zsh`
- `~/.config/zsh/git_identity.zsh` (generated from profile data)
- `~/.config/zsh/secrets.zsh` (generated from templates + local machine data)
- `~/.config/nvim/**` (native Neovim + mini.nvim config)

## Setup

1. Install `chezmoi` and `1password-cli`.
2. Initialize from this repo:

   ```sh
   chezmoi init /path/to/dotfiles/chezmoi
   ```

3. Create local per-machine data at `~/.config/chezmoi/chezmoi.toml`.

   Start from `chezmoi.toml.example` in the repo root:

   ```toml
   sourceDir = "/path/to/dotfiles/chezmoi"

   [data]
   profile = "personal"

   [data.gitIdentityByProfile.personal]
   name = "Your Name"
   email = "you@example.com"

   [data.secretEnvByProfile.personal]
   # EXAMPLE_TOKEN = "op://Private Vault/example item/credential"
   ```

4. Apply config:

   ```sh
   eval "$(op signin --account my.1password.com)"
   chezmoi apply
   ```

## Secrets and profiles

- `data.profile` controls which profile-specific values are rendered.
- Git identity exports are generated from `data.gitIdentityByProfile.<profile>`.
- Secrets are read at apply-time via `op read op://...` references.
- Each machine can point at different 1Password accounts/vaults/orgs by setting local data differently.
- If `chezmoi apply` renders templates that call `op read`, sign in to 1Password first (for example: `eval "$(op signin --account my.1password.com)"`).

## Global agent workflow

The workflow instructions require task worktrees for repository edits and the `no-slop` skill for prose.
Both profiles default to disabled. To enable them, add these values to the existing `[data]` section in your local chezmoi config:

```toml
agentWorkflowNorms = true
developmentWorkdir = "~/dev"
```

Set `developmentWorkdir` to the checkout root for that machine, such as `~/work`.
When omitted, it defaults to `~/dev`.
Canonical checkouts use `<workdir>/<repo>` and worktrees use `<workdir>/<repo>-<branch>`, with branch-name slashes replaced by hyphens.
Agents use `gco` to enter or create task worktrees and `gupdate` to enter the canonical checkout and fast-forward the default branch.
For requested cleanup, `gfresh` also runs `gprune`.
Pruning removes branches whose merged PR has the same tip, even without an upstream, and clean detached worktrees already in the default branch or a remote branch.
It preserves dirty worktrees and other branches with commits outside the default branch. It lists orphaned directories without deleting them.

Chezmoi renders one template, `chezmoi/.chezmoitemplates/agent-workflow.md`, into:

- `~/.config/opencode/AGENTS.md` for OpenCode.
- `~/.claude/rules/workflow.md` for Claude Code.
- `~/.codex/AGENTS.md` for Codex.
- `~/.agents/AGENTS.md` for other agents to load through their global instruction settings.

Other agents need their own configuration to load that shared file. It is not a universal discovery path.

Enabling the workflow also installs the complete `no-slop` skill at `~/.agents/skills/no-slop`.
OpenCode and Codex discover that directory. Claude Code uses a managed symlink at `~/.claude/skills/no-slop`.
Chezmoi downloads the skill from `saschb2b/skills`, pinned by commit and archive checksum in `chezmoi/.chezmoiexternal.toml.tmpl`.

Update that pin after reviewing an upstream version. Use chezmoi to update this skill rather than the Skills CLI.
The bundled linter requires Node.js, which the Brewfile includes.

Work-profile opt-in deploys these instructions while keeping personal OpenCode settings excluded.

Apply just the workflow files and skill:

```sh
mkdir -p ~/.agents/skills ~/.config/opencode ~/.claude/rules ~/.claude/skills ~/.codex
chezmoi apply ~/.agents/AGENTS.md ~/.config/opencode/AGENTS.md \
  ~/.claude/rules/workflow.md ~/.codex/AGENTS.md \
  ~/.agents/skills/no-slop ~/.claude/skills/no-slop
```

Check the installed skill against the pinned source:

```sh
chezmoi verify ~/.agents/skills/no-slop ~/.claude/skills/no-slop
test -f ~/.agents/skills/no-slop/SKILL.md
test -f ~/.agents/skills/no-slop/slop-lint.mjs
```

The `gh-stack` skill from `github/gh-stack` installs on every machine, whatever `agentWorkflowNorms` says.
Chezmoi pins it by commit and checksum in `chezmoi/.chezmoiexternal.toml.tmpl`, and `~/.claude/skills/gh-stack` is a managed symlink to `~/.agents/skills/gh-stack`.
The bootstrap script installs the `gh stack` extension the skill drives.
Check it with `chezmoi verify ~/.agents/skills/gh-stack ~/.claude/skills/gh-stack`.

Setting `agentWorkflowNorms = false` stops managing these files but does not delete previously deployed copies.
To disable active instructions, remove those four files after changing the flag.
The skill and Claude symlink also remain installed until removed.

## OpenCode tabs

`~/.config/opencode/cli.json` sets `tabs.mode` to `off`. Each new terminal starts one fresh
session and no tab strip, and the previous run's tabs are not restored. Reach earlier work with
`/sessions` (or `Ctrl+X` then `L`). This replaces the default `cwd` tab scope, which persists and
restores a tab set per directory in `~/.local/state/opencode/latest/tui/tabs.json`.

Set `tabs.mode` back to `auto` to restore the tab strip. A per-window scope that starts empty is
proposed upstream in [anomalyco/opencode#61063](https://github.com/anomalyco/opencode/issues/61063)
but is not available yet.

## Bootstrap

On first apply, chezmoi runs `chezmoi/run_once_after_10_bootstrap.sh` which:

- runs `brew bundle --global` when Homebrew is installed
- installs the persisted Mason tool inventory with headless Neovim when Neovim is installed

## Mason maintenance

Mason tools are declared in `chezmoi/private_dot_config/private_nvim/init.lua`. Interactive Neovim starts check for
missing packages and updates at most once every 24 hours. Run `mise run mason:update` to install or
update the full inventory immediately.

## Brewfile maintenance

A single `chezmoi/dot_Brewfile` is shared by every machine and applied to `~/.Brewfile`, which is
Homebrew's global Brewfile location. Install everything with `brew bundle --global`.

Run `mise run brew:sync` to fold the packages installed on the current machine into that file. The
task unions rather than replaces, so syncing on one machine never drops packages that only another
machine has installed. Removing a package from the inventory is a manual edit.

## OpenCode mode switching

Use `opencode-mode` to switch which OpenCode config new shells use:

- `opencode-mode pro` uses `~/.config/opencode/opencode.pro.jsonc` (OpenAI-only)
- `opencode-mode fallback` uses `~/.config/opencode/opencode.jsonc` (uses the OpenCode catalog by default)
- `opencode-mode status` shows the currently configured mode

The mode is stored in `~/.config/opencode/mode`. Open a new terminal after switching.

The work profile's OpenCode config reads `OPENROUTER_TOKEN`,
`SLACK_MCP_CLIENT_ID`, and `SLACK_MCP_CLIENT_SECRET` from the environment and
declares all three under `data.secretEnvByProfile.work`. A value that starts
with `sh:` runs as a command instead of `op read`, for a secret that is not an
item field. Sign in to the OAuth MCP servers once with `opencode mcp auth`.

Pro uses GPT-6 Astra for coding, GPT-6.1 Sol for planning and review, GPT-6 Luna for exploration and session maintenance, and GPT-6.1 Terra for general tasks and drafts, with medium and low reasoning effort respectively.
Fallback routes through OpenRouter and uses the open-weight models recommended in engdocs: DeepSeek V4.1 Flash for coding, Kimi K3 for planning and review, and GLM 5.3 Flash for exploration and session maintenance.

Model choices follow the [available catalog](https://opencode.ai/v2/docs/models) and [Terra release guidance](https://openai.com/index/introducing-gpt-6-1-terra).
Existing sessions retain their selected model. Use `/models` to change it.

Run `/opencode-review` to check for model updates and other configuration changes.
Chezmoi selects the checklist for the machine's profile. Personal reviews cover
both Pro and fallback, including model availability, reasoning variants, and pricing.
Work reviews use the OpenRouter catalog and engdocs recommendations.
The command proposes source diffs and asks before applying them.
