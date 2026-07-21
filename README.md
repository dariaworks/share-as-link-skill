# Share as Link — a Claude Code & Codex skill that turns any AI output into a live URL

> **Status: unreleased.** The skill is written and this repo is private until launch; it has not yet been exercised end-to-end against a live account.

Your agent just produced something worth keeping — a conversation, an analysis, an artifact.
This skill turns it into a **shareable live link in about ten seconds**, as-is.

No restructuring, no reformatting, no "let me turn this into a report first." Just a URL.

## What it will do

- Take whatever was just produced — chat output, an artifact, a markdown file — and
  publish it **verbatim** to a live URL, with light theming so it reads well.
- Hand back the link immediately, with a clean slug you can say out loud.
- Attach view analytics, so you can ask later whether anyone opened it.
- Warn you before publishing anything that looks sensitive — published pages are public URLs.

## Deliberately minimal

This skill publishes what you have. It does not restructure, rewrite, or redesign — that
restraint is the point, and it is what makes it a ten-second operation.

When the content deserves more:

- **Want it designed properly?** → [report-skills](https://github.com/dashaworks/report-skills)
  reshapes it into a real document and polishes it to a design bar.
- **Sending it to a specific person and want to know if they read it?** →
  the tracked-proposal skill in [report-skills](https://github.com/dashaworks/report-skills).

## Install

```bash
/plugin marketplace add dashaworks/share-as-link-skill
```

## How it works

Publishes through the **[ReportRoom](https://reportroom.io) MCP server** — one call, live URL
back, analytics attached. ReportRoom is a hosted service; the skill provisions a free account
in-conversation on first use, and published pages carry a small "Published with ReportRoom"
footer credit.

## Related skills

- [report-skills](https://github.com/dashaworks/report-skills) — the general bundle
- [data-room-skill](https://github.com/dashaworks/data-room-skill) — fundraising & M&A data rooms
- [seo-client-report-skill](https://github.com/dashaworks/seo-client-report-skill) — monthly SEO client reporting

## License

MIT — see [LICENSE](LICENSE).
