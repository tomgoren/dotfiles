OpenCode configuration review. Report findings and propose diffs only. Do not edit, apply, or push anything; ask before any write.

Work through these checks and short-circuit any that fail:

1. Version. Compare the installed version (opencode --version) with the latest release (brew info anomalyco/tap/opencode-v2, and the GitHub releases page). Flag a newer version.
2. Models. Read the model routing in ~/.config/opencode/opencode.jsonc. Check the OpenRouter catalog for new cheap or utility models and for retired ids. Re-read ~/workspace/internal-docs/vendor/retool_development/docs/basics/open-weight-ai-models.mdx (pull ~/workspace/internal-docs first) for the recommended list.
3. MCP servers. Run opencode mcp list. For each server in the config, check the engdocs approved-MCP list for a deprecated endpoint, a newer URL, or a better alternative. Flag anything that needs re-authentication.
4. Schema drift. Diff the config against https://opencode.ai/docs/ and the published schema at https://opencode.ai/config.json. Flag deprecated or renamed fields.
5. Skill pins. Check the no-slop and gh-stack pins in ~/dev/dotfiles/chezmoi/.chezmoiexternal.toml.tmpl against their upstream repos.

Then return a short report: one bullet per finding, each with the evidence and a proposed diff for ~/dev/dotfiles or ~/dev/workstation. State clearly when nothing changed.
