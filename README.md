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

## What it does

After install, Claude Code gets:

- the athenaeum MCP server (`remember` / `recall`), started by
  `hooks/launcher.sh` through `uv run`;
- a SessionStart hook that prepares the pinned release, builds the local search
  index and injects relevant wiki context;
- a UserPromptSubmit hook that surfaces knowledge pages relevant to your
  message;
- a PreCompact hook that reminds Claude to save observations before the
  context window is compacted.

## Configuration

The plugin has one setting, `knowledgePath` (default `~/knowledge`): the
directory athenaeum reads and writes. It is created on first start if missing.
Set it from `/plugin` or with `claude plugin configure
athenaeum@athenaeum-claude-plugin`. Every other knob is an `ATHENAEUM_*`
environment variable, listed in athenaeum's
[environment reference](https://github.com/Kromatic-Innovation/athenaeum/blob/main/docs/reference/environment.md).
Set `ATHENAEUM_DISABLED=1` to switch the recall hooks off.

## Data, network and credentials

- Your knowledge base stays on your machine, in `knowledgePath`. Caches and
  logs live under `~/.cache/athenaeum/` (or `ATHENAEUM_CACHE_DIR`).
- The plugin has no hosted service. The network is used to download the pinned
  `athenaeum` release from PyPI through `uv`.
- No credential is fetched unless you configure one. If you set an
  `ANTHROPIC_API_KEY`, athenaeum can use it for LLM topic extraction; without
  one it falls back to regex extraction. You can name a command that prints the
  key (`ATHENAEUM_ANTHROPIC_KEY_COMMAND`) or a 1Password reference. There are no
  defaults for either, and the SessionStart hook runs nothing for them until you
  set one.
- The hooks run shell scripts on your machine with your permissions. Read them
  in `hooks/` before installing.

## Troubleshooting

### `uv` is missing

The session still starts and prints a message naming `uv`. Install it from
<https://docs.astral.sh/uv/getting-started/installation/>, then start a new
session. If the MCP tools are still missing, run `/plugin`, open athenaeum, save
its configuration and start another session: Claude Code caches a failed first
MCP connection for about 15 minutes.

### Recovering from an interrupted first run

The first session builds the pinned release in the background. If that build is
killed (closed laptop, reboot), the next session notices the stale lock in
`~/.cache/athenaeum/claude-code-plugin/`, says so, and restarts the build. The
build log is `prepare.log` in that directory. To force a clean retry, remove the
`prepare.lock` directory there.

### What we could not verify

The launcher and hooks are tested in athenaeum's own CI. This repo's CI only
checks JSON validity, shell syntax and that the paths the manifests name exist.
Windows is not tested.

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

Vendored from athenaeum commit `47d8792458a04e5a75a93a686478a00d16687554`.

## Issues, contributions and security

This repo is a packaged copy: the hooks are synced from athenaeum, so changes
are made there, not here. Please open issues and pull requests at
[Kromatic-Innovation/athenaeum](https://github.com/Kromatic-Innovation/athenaeum/issues).
See its
[CONTRIBUTING.md](https://github.com/Kromatic-Innovation/athenaeum/blob/main/CONTRIBUTING.md).
To report a vulnerability, follow
[SECURITY.md](https://github.com/Kromatic-Innovation/athenaeum/blob/main/SECURITY.md)
(also summarized in `SECURITY.md` here).

## License

Apache-2.0. See `LICENSE`.
