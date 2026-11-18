# athenaeum-claude-plugin

Claude Code plugin and self-hosted marketplace for
[athenaeum](https://github.com/Kromatic-Innovation/athenaeum), an
entity-centric long-term memory system for AI agents. The plugin registers the
athenaeum MCP server (`remember` / `recall`) and the passive SessionStart,
UserPromptSubmit and PreCompact recall hooks, all run through a pinned
athenaeum release from PyPI. No system-wide `pip install` is needed.

This repo holds only the manifest, the hooks and the launcher. The athenaeum
package itself lives in the main repo and on PyPI.

## Prerequisites

- [Claude Code](https://claude.com/claude-code)
- [`uv`](https://docs.astral.sh/uv/). It is required, with no pip fallback. If
  `uv` is missing, the session still starts and shows a message saying what to
  install.

## Install

```text
/plugin marketplace add Kromatic-Innovation/athenaeum-claude-plugin
/plugin install athenaeum@athenaeum-claude-plugin
```

The first session after install builds the pinned athenaeum release in the
background, so recall runs in reduced (FTS5-only) mode until that finishes.

## Uninstall

```text
/plugin uninstall athenaeum@athenaeum-claude-plugin
/plugin marketplace remove athenaeum-claude-plugin
```

## Version pin

`.claude-plugin/plugin.json`'s `version` is the one athenaeum release this
plugin runs through `uv` (see `hooks/launcher.sh`). It is bumped at each
athenaeum release, not on every merge. `.claude-plugin/marketplace.json`
carries the same version.

## Vendored hooks

`hooks/session-start-recall.sh`, `hooks/user-prompt-recall.sh`,
`hooks/wiki-context-inject.sh` and `hooks/pre-compact-save.sh` are verbatim
copies of the scripts in athenaeum's `examples/claude-code/`. Do not edit them
here; change them in athenaeum and re-sync. `hooks/launcher.sh` is the only
file that originates in this repo's staged tree
(`examples/claude-code-plugin/` in athenaeum). Sync steps are in athenaeum's
`examples/claude-code-plugin/README.md`.

Vendored from athenaeum commit `60f851e8ee9d0586164b47dcdfd6926f7206a864`.

## License

Apache-2.0. See `LICENSE`.
