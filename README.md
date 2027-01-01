# athenaeum-claude-plugin

Claude Code plugin and self-hosted marketplace for
[athenaeum](https://github.com/Kromatic-Innovation/athenaeum), an
entity-centric long-term memory system for AI agents. The plugin registers the
athenaeum MCP server (`remember` / `recall`) and the passive SessionStart,
UserPromptSubmit and PreCompact recall hooks, and adds the
`/athenaeum:compile` command. Everything that needs athenaeum runs a pinned
release from PyPI. No system-wide `pip install` is needed.

This repo holds only the manifest, the hooks, the command and the launcher. The
athenaeum package itself lives in the main repo and on PyPI.

## Prerequisites

- [Claude Code](https://claude.com/claude-code)
- [`uv`](https://docs.astral.sh/uv/), which runs athenaeum. It is
  required, with no pip fallback. If `uv` is missing, the session still starts
  and shows a message saying what to install.
- `git`. Claude Code uses it to add the marketplace, and athenaeum uses it to
  keep the history of your knowledge folder.

## Install

```text
/plugin marketplace add Kromatic-Innovation/athenaeum-claude-plugin
/plugin install athenaeum@athenaeum-claude-plugin
```

The first session after install builds the pinned athenaeum release in the
background. Until it is ready, the hooks that run athenaeum add nothing, and the
search index is built at the next session start.

## What it does

After install, Claude Code gets:

- the athenaeum MCP server (`remember` / `recall`), started by
  `hooks/launcher.sh` through `uv run`;
- SessionStart hooks that prepare the pinned release, build the local search
  index, inject relevant wiki context and show the decision-queue notice;
- a UserPromptSubmit hook that surfaces knowledge pages relevant to your
  message;
- a PreCompact hook that reminds Claude to save observations before the
  context window is compacted;
- the `/athenaeum:compile` command, which turns saved notes into wiki pages.

A hook that fails never blocks the session or the prompt. You see one message
per hook per session, naming a log under
`~/.cache/athenaeum/claude-code-plugin/`.

## How notes become pages

1. **You save a note.** Claude calls `remember`. The note is a small file under
   `raw/` in your knowledge folder (`~/knowledge` unless you set another).
2. **The note is not lost while it waits.** `recall` can return it, marked
   `[uncompiled]`.
3. **A compile turns notes into pages.** It reads the waiting notes, asks a
   model to sort their facts, writes pages under `wiki/`, saves them in git and
   updates the search index.

**A compile happens only when you ask for it.** No hook of this plugin
compiles. Type:

```text
/athenaeum:compile
```

Claude runs the compile and tells you how many pages it wrote, how many notes
are left and what went wrong. If Claude Code is not logged in for command-line
use, run `claude` in a terminal, type `/login`, and compile again. No note is
lost. If your knowledge folder is not set up as a store, the compile changes
nothing and names the command that sets it up (see "Setting up the knowledge
store").

**What one compile uses.**

- On a new knowledge folder with no `ANTHROPIC_API_KEY` set, the compile uses
  your Claude Code login (`llm.provider: claude-cli`), so it counts against
  your plan's usage limits. In earlier tests one note took about 2 to 3 model
  calls and 17 to 50 seconds.
- With `llm.provider: api` in `athenaeum.yaml`, it is billed to your API key.
  By default it stops at $10 per compile and $20 per day.
- One compile takes at most 50 new notes and 800 model calls.
  `/athenaeum:compile` also stops after 8 minutes. Run it again for the rest.
- It also uses your computer's processor and disk for the search index. The
  first compile may download athenaeum and a small search model.

### Compile without typing

This is **off** unless you set it up. It needs athenaeum installed as its own
command, because a hook or a timer cannot use the plugin's copy. Install the
same version the plugin uses (`version` in `.claude-plugin/plugin.json`):

```bash
uv tool install --python 3.13 'athenaeum==<version>'
```

Update it when you update the plugin. Then choose one of these.

**Once a day.** athenaeum writes the timer for your system:

```bash
athenaeum schedule install --path ~/knowledge
athenaeum schedule remove    # turns it off again
```

**At the end of each session.** Add this to `~/.claude/settings.json`:

```json
{
  "hooks": {
    "SessionEnd": [
      {
        "matcher": "",
        "hooks": [
          {
            "type": "command",
            "command": "athenaeum-claude-lifecycle session-end 2>/dev/null || true",
            "timeout": 5
          }
        ]
      }
    ]
  }
}
```

It starts the compile in the background. If Claude Code cannot find the
command, write its full path (`uv tool dir --bin` shows the folder). For a
knowledge folder other than `~/knowledge`, set `KNOWLEDGE_ROOT` to it.

Add only this `SessionEnd` entry. The plugin already runs the other athenaeum
hooks, and adding them by hand would run them twice. `athenaeum doctor`
recognises the plugin and warns about such a double set.

## Setting up the knowledge store

At each server start, and before a compile, the launcher runs `athenaeum init`
if the store was never set up. `init` makes a git repository and commits what is
there, so it runs only when the folder is missing or empty, or holds nothing but
what athenaeum makes before `init`: the marker configuration (also with the empty
`storage: intake_roots: []` that a failed compile adds to it) or
`wiki/_decisions_queue.jsonl`, the lock and journal, and notes under
`raw/<source>/` with athenaeum's own file names. A folder with anything else, or
one that cannot be listed, is left alone; `hooks/launcher.sh init --path
<folder>` sets it up if you want that.

## Configuration

The plugin has one setting, `knowledgePath` (default `~/knowledge`): the
directory athenaeum reads and writes. It is created on first start if missing.
A folder set there is used by the MCP server and by every hook. With the option
unset, the hooks use `KNOWLEDGE_ROOT` and then `~/knowledge`; the server does
not read `KNOWLEDGE_ROOT`. After you change the option, start a new session.
Set it from `/plugin` or with `claude plugin configure
athenaeum@athenaeum-claude-plugin`. Every other knob is an `ATHENAEUM_*`
environment variable, listed in athenaeum's
[environment reference](https://github.com/Kromatic-Innovation/athenaeum/blob/main/docs/reference/environment.md).
Set `ATHENAEUM_DISABLED=1` to switch the recall hooks off.

## Data, network and credentials

- Your knowledge base stays on your machine, in `knowledgePath`. Caches and
  logs live under `~/.cache/athenaeum/` (or `ATHENAEUM_CACHE_DIR`).
- The plugin has no hosted service. The network is used to download the pinned
  `athenaeum` release from PyPI through `uv`, and a small search model.
- A compile sends the waiting notes to a model, through your Claude Code login
  or your API key (see "How notes become pages"). It runs only when you ask for
  it or set up a timer or a `SessionEnd` hook for it.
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

## Removing the plugin

```text
/plugin uninstall athenaeum@athenaeum-claude-plugin
/plugin marketplace remove athenaeum-claude-plugin
```

Also undo anything you set up above: `athenaeum schedule remove`, the
`SessionEnd` entry, and `uv tool uninstall athenaeum`.

Uninstalling the plugin leaves `uv`'s downloads on your disk (about 535 MB in
our test). `uv` shares them with every other project that uses it, so remove
them only if that is all right:

```bash
uv cache clean              # ALL of uv's download cache, for every project;
                            # other projects download again when next run
uv python list --only-installed --managed-python
uv python uninstall 3.13    # only if uv installed it for this plugin and
                            # nothing else needs it
```

athenaeum also keeps a search index and logs in `~/.cache/athenaeum` (and any
`config.env` you wrote there). The search model is in `~/.cache/chroma`, which
other programs may share. Your knowledge folder is your data. Keep it unless
you want to delete your notes and pages.

## Version pin

`.claude-plugin/plugin.json`'s `version` is the one athenaeum release this
plugin runs through `uv` (see `hooks/launcher.sh`). It is bumped at each
athenaeum release, not on every merge. `.claude-plugin/marketplace.json`
carries the same version.

## Vendored hooks

`hooks/session-start-recall.sh`, `hooks/wiki-context-inject.sh` and
`hooks/pre-compact-save.sh` are verbatim copies of the scripts in athenaeum's
`examples/claude-code/`. `hooks/launcher.sh` and `commands/compile.md` are
verbatim copies from this repo's staged tree (`examples/claude-code-plugin/` in
athenaeum). Do not edit any of them here; change them in athenaeum and re-sync.
Sync steps are in athenaeum's `examples/claude-code-plugin/README.md`.

Vendored from athenaeum commit `092d4907c1d271e1f72f8fe5aea1f87e0a8c5100`.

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
