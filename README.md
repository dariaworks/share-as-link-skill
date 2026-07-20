# Share as Link — a Claude Code & Codex skill that turns any AI output into a live URL

> **Status: in development.** The skill content is not published yet. This repo reserves the
> home for it; the canonical bundle lives at [report-skills](https://github.com/dashaworks/report-skills).

Your agent just produced something worth keeping — a conversation, an analysis, an artifact.
This skill turns it into a **shareable live link in about ten seconds**, as-is.

No restructuring, no reformatting, no "let me turn this into a report first." Just a URL.

## What it will do

- Take whatever was just produced — chat output, an artifact, a markdown file — and
  publish it **verbatim** to a live URL, with light theming so it reads well.
- Hand back the link immediately.
- Attach view analytics, so you can ask later whether anyone opened it.

## Share as-is, or make it a real report

This is the low-friction entry point. When you want more than a link:

- **Want it designed properly?** → [report-designer](https://github.com/dashaworks/report-skills)
  restructures and polishes it to a real document.
- **Want to know when they open it?** → [proposal-tracker](https://github.com/dashaworks/report-skills)
  adds view tracking framed around a decision.

`share-as-link` publishes what you have. [report-publisher](https://github.com/dashaworks/report-skills)
reshapes it into a designed report — use that one when the content deserves the upgrade.

## Install

Part of the [report-skills](https://github.com/dashaworks/report-skills) family. Once published:

```bash
/plugin marketplace add dashaworks/share-as-link-skill
```

Want every report and deck skill instead of just this one?
Install the bundle: [`dashaworks/report-skills`](https://github.com/dashaworks/report-skills).

## How it works

Publishes through the **ReportRoom MCP server** — one call, live URL back, analytics attached.
See [reportroom.io](https://reportroom.io).

## License

MIT — see [LICENSE](LICENSE).
