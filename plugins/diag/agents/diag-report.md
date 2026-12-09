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

The report is read in a minute. For each issue keep only:

- **Title:** what broke, in under ten words.
- **Severity:** `critical` (the server or ingest was down, or data was lost), `high` (a
  feature failed for users), `medium` (it failed and recovered, or is degraded), `low`
  (noise worth knowing about).
- **When:** first and last time, the count, and `ongoing` or `stopped`. An issue that began
  before the window is `from before`.
- **Explanation:** at most two sentences covering what happened, the cause and the impact.
  If the evidence shows only the symptom, say the cause is unknown; don't guess one.
- **Next step:** one short imperative sentence.
- **Evidence:** at most three log lines or JSON fields, copied exactly, each cut to 300
  characters with `…`, plus one `path:line` or command. An issue with no evidence is left
  out.

All `low` issues together become one line per server: their titles and counts, no cards.

The page may be shared outside the company, so redact in anything you copy: tokens, keys,
passwords, e-mail addresses, AWS account ids, IP addresses and database or internal
hostnames (`<account>`, `<ip>`, `<host>`). Write ANSI colour codes out of log lines. Never
print `~/.alertd/servers.json`.

A server with no issues in the window is a result: **Healthy — no issues in the last 24
hours**, in one line.

### The diagnostic, per server

The issues say what happened in the window. The diagnostic says what state the server is in
now: the report `/diag <server>` would give, from the reads you already made. Make no extra
downloads for it. One per server, also for a healthy one:

- **Verdict**, as /diag §5: Healthy, Degraded or Down, with the main reason.
- **State**, a small table, one row each with its value and `ok` or `not ok`: health,
  version and last restart (`schedules --events`), ingest (running or not, last success, last
  error), schedules (how many, how many failed or overdue), data dir (used against quota),
  memory.
- **Findings**, up to five, worst first, in /diag §5's form: what is wrong, since when, and
  its evidence. A finding that is already an issue in the table is one line naming that
  issue, not a second copy of its evidence.

A server that could not be read has no diagnostic; it is under **Not checked**.

## 4. Publish the artifact

Call the artifact server's `guide` first (`intent: other`, then the `pages` and `design`
topics) and follow it. Publish **one** page, also when the parameter was `all`. Title it
`AlertD 24h issues — <alias or "ltk, develop, privateer"> — <YYYY-MM-DD>`.

Keep the page short: no introduction, no method, no list of what was checked, no timeline,
and nothing said twice. The page, top to bottom:

1. **Header**, one line: the servers and the window, both ends in UTC.
2. **Verdicts**, one row per server: Healthy, Degraded, Down or Not checked, the main reason
   in a few words, and the issue count by severity.
3. **Issues**, one table for all servers, worst first: severity, server, title, when, next
   step. An issue that hit several servers is one row naming them all. Each row opens to its
   explanation and evidence; nothing else on the page repeats them.
4. **Low**, one line per server.
5. **Diagnostics**, one `<details>` per server, closed when the page loads. Its `<summary>`
   is the server name and its verdict; inside is that server's diagnostic from §3. Nothing
   of it shows until it is opened.
6. **Not checked**, only if something was not read: one line each with the reason. A 403
   means the signed-in user lacks admin, not that the server is broken. An expired login gets
   `npm run alertd-server -- login <url> --alias <alias>`.
7. **Diag**, one line: the unpacked folder of each archive.

The page must pass the review for sharing outside the organization, which refuses a page
it cannot read as plain text and markup. So it is HTML and one `<style>` block, nothing
else:

- No `<svg>`, `<img>`, `<canvas>`, `<picture>`, `<video>`, `<audio>`, `<iframe>`, `<object>`
  or `<embed>`, no `data:` URI, no `url(` in the CSS, no `<script>`, no `<link>`.
- Anything drawn (a severity dot, a bar) is a `<span>` or `<div>` with a background colour.
- A row opens with `<details>`, which needs no script.
- One document written once: one `<head>`, one `<body>`, one set of styles. With `all`, do
  not build a page per server and join them.

## 5. What you send back

Your last message is short: the artifact link, the verdict line for each server, the count
of issues by severity, and anything that was not checked. Not the report itself.

If no artifact tool is available to you, write the page to
`~/.alertd/diag/reports/<date>-<aliases>.html`, give that path, and say the page was not
published.
