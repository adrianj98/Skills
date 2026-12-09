# diag

`/diag <name>` pulls an AlertD server's diagnostics with alertd-core's
`npm run alertd-server` and says what is wrong with it.

- **Names stick.** The first time you use a name, give its URL (or `/diag` asks for it). It logs in
  with `--alias <name>`, and the CLI's `~/.alertd/servers.json` remembers it. After that, `/diag ltk`
  is enough.
- **Full diag first, in the background.** It starts downloading the whole `data/` archive into
  `~/.alertd/diag/<name>/<time>/`. While that builds, it reads the live server (health, ingest,
  schedules, log tails) and posts a **Preliminary** report. When the archive lands, it searches
  all of it. If the conclusion is the same, it just says so in one line. Otherwise it posts a
  final report that starts with what changed. If the download fails, it
  finishes from live reads and says why.
- **Only a name → a diagnosis.** From that, it reports **Healthy**, **Degraded** or **Down**
  with up to five findings. Each one shows its evidence: the real log lines in a code block,
  with their path, line number and timestamp, how many times and since when, and the exact API
  fields.
- **Runs anywhere.** The CLI exists only in alertd-core, so outside it `/diag` runs from an
  `~/projects/alertd-core.git` worktree, `develop` first.
- **Read-only.** It never calls a route that writes unless you ask for that exact action.

## `diag-report`: the last 24 hours, as an artifact

The plugin also ships an agent. Ask for it by name with a server, or with `all`:

```text
@diag-report
@diag-report ltk
@diag-report all
```

- **No name** lists the known servers with their URL and login state, and stops there.

- **`all`** is ltk, develop and privateer, read side by side and published as one page.
- **Every issue in the window**, not the top five. It downloads the archive with `--since 24h`,
  reads the live server, and groups log lines into issues by cause.
- **Short.** One page read in a minute: a verdict per server, then one table of issues (severity,
  server, title, when, next step). A row opens to two sentences of explanation and at most three
  log lines. Low-severity noise is one line per server. Its reply is only the link and the
  verdicts.
- **A diagnostic per server, folded.** Under the issues, each server has a closed block with
  what `/diag` would report now: the verdict, a state table (health, version, ingest, schedules,
  data dir, memory) and up to five findings.
- **Shareable.** The page is plain HTML and CSS (no SVG, images or scripts), and account ids,
  IPs, hostnames, e-mails and secrets are redacted from the evidence.
- **It never asks.** A server it cannot read (unknown name, expired login, no admin) is listed
  under **Not checked** with the command that fixes it.

```bash
claude plugin install diag@adrianj98-skills
```
