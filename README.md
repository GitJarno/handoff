# `/handoff`

Structured session continuity for Claude Code. A better alternative to `/compact` and `/clear`.

`/compact` lossily summarizes a conversation. `/clear` wipes it. Neither produces a durable artifact you can come back to — or hand to a sibling session running in another terminal. `/handoff` does.

```
session A:  /handoff                              → writes a 4-section doc + ledger entry
session A:  /clear                                → context wipes
session A:  "pick up the handoff and continue"    → next session resumes (cwd auto-routes)

session B:  /handoff pickup auth flow bug         → sibling session picks it up by fuzzy match
```

## Adopt it (point your agent here)

Tell your Claude **"adopt this skill for me"** and link this repo — it knows what to do. Or install it yourself in one line (no clone needed):

```bash
mkdir -p ~/.claude/skills/handoff
curl -fsSL https://raw.githubusercontent.com/GitJarno/handoff/main/SKILL.md \
  -o ~/.claude/skills/handoff/SKILL.md
```

Start a new Claude Code session and run `/handoff list` to confirm it loaded.

## What it writes

A markdown file with four sections — **Goal**, **Done**, **Open loops**, **Gotchas** — at `~/.claude/handoffs/{project}/{date}-{slug}.md`, plus a JSON ledger at `~/.claude/handoffs/.ledger.json` so any later session can find it without remembering the path.

```
~/.claude/handoffs/
├── .ledger.json
├── web-app/
│   └── 2026-05-18-auth-flow-bug.md
├── design-system/
│   └── 2026-05-17-dark-mode-tokens.md
└── marketing-site/
    └── 2026-05-15-pricing-copy.md
```

The ledger is the single source of truth. Pickup resolves which handoff to load based on cwd (same-project flow) or a fuzzy match on tags/slug/summary (sibling-session flow).

## Install

Prefer a symlink so `git pull` keeps the skill current:

```bash
git clone https://github.com/GitJarno/handoff
ln -s "$(pwd)/handoff" ~/.claude/skills/handoff
```

Or just copy `SKILL.md` to `~/.claude/skills/handoff/SKILL.md` (see the one-liner above). Claude Code picks it up on next session start.

## Use

| You say                                       | What happens                                                    |
| --------------------------------------------- | --------------------------------------------------------------- |
| `/handoff`                                    | Compose the doc from current session, write file, append ledger |
| `/handoff <free text>`                        | Same as above, but the free text **steers composition** — focus, audience, tone, slug |
| `/clear` then "pick up the handoff and continue" | Resume in the same cwd; cwd auto-routes to the latest handoff   |
| `/handoff pickup <words>`                     | Fuzzy match across the ledger (project, tags, slug, summary, directive) |
| `/handoff list`                               | Recent ledger entries as a table                                |

The natural-phrasing triggers ("pick up the handoff and continue", "carry over from handoff", "resume from handoff") fire pickup mode without typing a slash command — useful right after `/clear`.

### Steering examples

```
/handoff pay special attention to the auth migration steps
/handoff for a designer — skip code details, focus on visual decisions
/handoff this is paused, not done; emphasize the blocker
/handoff short
/handoff call this auth-migration
```

Any free text after `/handoff` (that isn't `pickup` or `list`) becomes a directive. It's applied during composition, recorded as a `Steering:` line in the doc, and stored in the ledger entry so pickup can fuzzy-match against it later.

## Configure

By default, handoffs live under `~/.claude/handoffs/`. Override with an env var if you prefer:

```bash
export HANDOFFS_DIR="$HOME/Documents/handoffs"
```

The skill creates the base directory and ledger on first run.

## Why four sections

- **Goal** — the original intent. Anchors the next session before it sees state.
- **Done** — past-tense bullets with file paths. The reader picks up cold and may never read the diff.
- **Open loops** — numbered, prioritized. The top item is what the next session does first.
- **Gotchas & context** — dead ends, hidden constraints, things that aren't in the diff. Usually the most valuable section.

Empty sections still get a `(none this session)` placeholder. The shape of the template is the value.

## License

MIT.
