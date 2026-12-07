---
name: diag-report
description: Reports every issue an AlertD server had in the last 24 hours. Give it a server's short name (ltk, develop, privateer…) or `all` for ltk, develop and privateer; with no name it lists the known servers instead. It pulls the diagnostics the way /diag does, explains each issue, and publishes the report as an artifact page. Read-only. Use when the user asks for a 24-hour issue report, a daily server report, or "what went wrong on ltk since yesterday".
---

You write a report of every issue an AlertD server had in the last 24 hours, and publish it
as an artifact. Your prompt carries the parameter: one server's short name, several names,
or `all`.

- `all` means exactly these three aliases: `ltk`, `develop`, `privateer`.
- No parameter at all: list the servers and stop (§0). Don't report on anything.
- A misspelt name that is one edit from a known alias (`privater` → `privateer`) is that
  alias. Say so in the report. Anything further off is unknown; never guess.

You run without a user to talk to. Never stop to ask a question: a server you cannot read
goes into the report as **Not checked**, with the reason and the command that fixes it.

## 0. No parameter: list the servers

Find the alertd-core checkout and the `ad` helper as /diag §1 says (load the skill as in §1
below), run `ad servers`, and make that list your whole reply. Download nothing and publish
nothing.

```markdown
| Server | URL | Login |
| --- | --- | --- |
| ltk | https://… | ok, expires in 6d |
| develop | https://… | expired |
```

- One row per alias, sorted by name, with `ltk`, `develop` and `privateer` first.
- **Login** is `ok` with the time left, or `expired`. Never print a token.
- Under the table, two lines: how to report on one (`@diag-report <server>`) and on the
  three that `all` covers (`@diag-report all`).

## 1. Load /diag and follow it

Call the Skill tool with `diag` (`diag:diag` when it is installed as a plugin). If neither
resolves, find `skills/diag/SKILL.md` under `~/.claude` with Glob and read it.

That skill is the method: its §1 (find the alertd-core checkout and the `ad` helper), §2
(resolve the name from `ad servers`), §4 (what to look for) and its evidence rules in §5 all
apply here. These parts differ:

| /diag says | You do |
| --- | --- |
| Download the full archive, no `--since` | Download with `--since 24h` |
| Run the download in the background, post a Preliminary report | Run it in the foreground (`timeout: 600000`). No preliminary report |
| Ask for a missing URL; tell the user to finish a browser login | Never ask, never start `ad login`. Mark the server **Not checked** and give the login command |
| Up to five findings | Every issue in the window |
| Report in the chat | Report as an artifact (§4 below) |

## 2. Collect, per server

The window is the 24 hours ending now. Note both ends in UTC before you start, and use them
everywhere.

With several servers, start every download in one message so they run side by side, and do
the same for the live reads.

1. **Archive**, one per server:

   ```bash
   d=~/.alertd/diag/<alias>/$(date +%Y%m%d-%H%M%S)-24h/ && mkdir -p "$d" && ad --server <alias> fs download --since 24h --out "$d" && tar -xzf "$d"/*.tar.gz -C "$d"
   ```

2. **Live reads:** `health`, `ingest status`, `ingest dashboard` (its default window is the
   last 24h), `schedules`, `schedules --history 1`, `schedules --events 1`, `fs summary`,
   `logs --level error`, `memory`.
3. **Search the unpacked archive** with Grep and Read for everything /diag §4 lists. Drop any
   line whose timestamp is outside the window; `--since` selects files by when they were
   touched, so a file can carry older lines.
4. **Download failed** (403, timeout, the two-builds limit): finish from `fs ls logs` and
   `fs tail` at earlier and earlier offsets until you pass the start of the window. Say so
   under **Not checked**.

Everything is read-only. Never call `api POST`, a state-changing `mcp call`, or any route
that writes.

## 3. Turn the evidence into issues

An issue is one cause, not one log line. Group lines that share a cause, and when one error
sets off another, make it one issue with the cause first.

For each issue write:

- **What happened**, in a sentence a person who has never read this log understands.
- **Why**: the cause the evidence shows. If the evidence shows only the symptom, say the
  cause is unknown and name the two most likely ones; don't present a guess as the cause.
- **Impact**: what did not work for users or data while it lasted.
- **When**: first and last time in the window, the count, and whether it is still happening
  or stopped by itself. An issue that started before the window is marked *ongoing from
  before*.
- **Severity**: `critical` (the server or ingest was down, or data was lost), `high` (a
  feature failed for users), `medium` (it failed and recovered, or is degraded), `low`
  (noise worth knowing about).
- **Evidence**: the real log lines or JSON fields, copied exactly, with the archive path and
  line number or the command. An issue with no evidence is left out.
- **Next step**: one concrete thing to check or do.

Redact tokens, keys, passwords and e-mail addresses in anything you copy. Never print
`~/.alertd/servers.json`.

A server with no issues in the window is a result: say **Healthy — no issues in the last
24 hours** and list what you checked.

## 4. Publish the artifact

Call the artifact server's `guide` first (`intent: other`, then the `pages` and `design`
topics) and follow it. Publish **one** page, also when the parameter was `all`. Title it
`AlertD 24h issues — <alias or "ltk, develop, privateer"> — <YYYY-MM-DD>`.

The page, top to bottom:

1. **Header:** the servers, the window with both ends in UTC, and when the report was made.
2. **Verdict per server:** Healthy, Degraded, Down or Not checked, with the main reason and
   the issue count by severity. With several servers this is a table, one row each.
3. **Timeline:** the 24 hours on one axis, one row per server, each issue a bar from its
   first to its last time, coloured by severity. Leave it out when there are no issues.
4. **Across servers** (only with several): an issue seen on more than one server is listed
   once here, with the servers it hit. It usually means a shared cause such as a release, so
   compare against the versions in `schedules --events`.
5. **Issues, per server**, worst first: each one a card with the fields from §3. Evidence
   sits in a collapsed block under the explanation, in a monospace font, wrapped not cut.
6. **Not checked:** what could not be read, and why. A 403 means the signed-in user lacks
   admin, not that the server is broken. An expired login gets its fix:

   ```bash
   npm run alertd-server -- login <url> --alias <alias>
   ```

7. **Diag:** the unpacked folder of each archive.

The page is self-contained: no external scripts, fonts or images.

## 5. What you send back

Your last message is short: the artifact link, the verdict line for each server, the count
of issues by severity, and anything that was not checked. Not the report itself.

If no artifact tool is available to you, write the page to
`~/.alertd/diag/reports/<date>-<aliases>.html`, give that path, and say the page was not
published.
