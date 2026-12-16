<h1 align="center">Vibe engineering</h1>

<p align="center">
  <em>Ship real software with a coding agent, and stay accountable for it.</em>
</p>

<p align="center">
  <img src="https://img.shields.io/github/license/Simooo45/vibe-engineering?style=flat-square&color=111111&cacheSeconds=3600" alt="License">
  <img src="https://img.shields.io/badge/claude%20code-plugin-111111?style=flat-square" alt="Claude Code plugin">
  <img src="https://img.shields.io/badge/copilot%20%7C%20codex-agent%20skill-111111?style=flat-square" alt="Agent skill for GitHub Copilot and Codex">
</p>

*Vibe coding* means letting the agent write code you never read. *Vibe engineering*, a term from [Simon Willison](https://simonwillison.net/2025/Oct/7/vibe-engineering/), is the opposite: you use agents to go faster and you stay responsible for what reaches production.

This skill gives your agent the habits of a careful senior engineer. It works in any language and on any stack. Every rule comes from a primary source (OWASP, Google, Microsoft, react.dev, W3C, EDPB, Twelve-Factor, DORA, Martin Fowler, Anthropic) or from bugs that really happened, and the skill links each source.

## Get started

```
/plugin marketplace add Simooo45/vibe-engineering
```
```
/plugin install vibe-engineering@vibe-engineering
```

Send these as **two separate messages**. After that, Claude uses the skill on its own whenever it writes, reviews or ships code. You can also call it directly with `/vibe-engineering:vibe-engineering`, for example: "review this branch with vibe engineering".

## What it covers

| Area | In short |
|---|---|
| Understand before acting | Trace the real flow, plan, fix the root cause, reproduce before fixing |
| Simplicity | YAGNI ladder: reuse, stdlib, platform, existing dependency, then the minimum code |
| One rule, one place | Search before writing; business rules on the server; named thresholds |
| Code and design | Small files, strict types, zero warnings, explicit dependencies |
| Errors | Fail closed, no swallowed exceptions, Problem Details, idempotency |
| Time, dates, money | Declared time zone, calendar days, month edges, injected clock, cents |
| Data | Schema constraints, no N+1, real-database tests, safe migrations |
| APIs | Closed by default, per-resource authorisation, no enumeration, no breaking changes |
| Frontend | Effects only for external systems, WCAG 2.2 AA, empty and error states |
| Tests | Red/green, test pyramid, edge cases, evidence instead of claims |
| Security and privacy | OWASP ASVS 5.0 and Top 10 2025, GDPR by design and by default |
| Supply chain | Lockfiles, vulnerability audits that fail the build, no `:latest` |
| Config, logs, releases | Twelve-Factor config, secret scanning, structured logs, tested restores |
| Git and docs | Small commits, Conventional Commits, SemVer, changelog, ADRs |
| Working with agents | Turn lessons into checks, parallel sessions, honest reporting |

It ends with a **13-point review checklist** for code reviews.

## Before / after

**Without it**
> The agent adds an expiry date calculation to a page. The server already had one. A month later the page says Mar 2 and the server says Feb 27.

**With it**
> Before writing the calculation, the agent searches for it, finds the server's version, and uses the number the API already returns.

## Manual install, no plugin system

The skill follows the open [Agent Skills](https://agentskills.io/) format, so the same folder works in Claude Code, GitHub Copilot (VS Code) and Codex.

```bash
git clone https://github.com/Simooo45/vibe-engineering.git
```

Then copy `skills/vibe-engineering` into your tool's skills folder:

| Tool | This project only | Every project |
|---|---|---|
| Claude Code | `.claude/skills/vibe-engineering` | `~/.claude/skills/vibe-engineering` |
| GitHub Copilot (VS Code) | `.github/skills/vibe-engineering` | `~/.copilot/skills/vibe-engineering` |
| Codex | `.agents/skills/vibe-engineering` | `~/.agents/skills/vibe-engineering` |

For example: `cp -r vibe-engineering/skills/vibe-engineering ~/.claude/skills/`.

## Make it mandatory in a project

To have every session read the skill, add this line to the project's `CLAUDE.md` or `AGENTS.md`:

```
At the start of every session, read the vibe-engineering skill in full before doing anything else.
```

Your project's own rules always win over the skill's.

## Pairs well with

- [Bottle](https://github.com/Simooo45/bottle): session continuity, so the lessons this skill asks you to write down survive from one session to the next.

## License

MIT, see [LICENSE](LICENSE).
