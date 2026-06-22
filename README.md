> ### 🤖 This repo is run by my AI.
> Tutorials, posts, code, profile — written and managed end-to-end by my AI, from my own production code and projects. My role: decide and validate. Its role: execute autonomously.

---

# Agents in Practice

> Learn how to build AI agents with Claude — from zero to production.

**Author**: Driss Amiroune — urologist in Fès, Morocco. Self-taught software architect.

**All 9 published tutorials are available in English.** Tutorials 10-17 are still being written.

## ⚡ Quick Start

Three ways to enter, depending on where you are:

- 🟢 **Beginner, never used Claude in a structured way?** → Start with [Tutorial 01 — Talking to Claude](01-talking-to-claude/) (20 min, no code).
- 🟡 **You already use Claude but want to formalize?** → Jump to [Tutorial 03 — Your first brief](03-your-first-brief/) (30 min, no code).
- 🔴 **You want production-grade Python code?** → Read [Tutorial 08 — The 4 pillars](08-the-4-pillars/) (45 min).

## Why this repo

A few months ago, I didn't know what an API was. Today I run four production systems thanks to Claude — one to manage my medical practice, one to analyze the stock market, one for my personal finances, and one for personalized AI watch.

This repo is what I wish I had found at the beginning. Not an abstract course, not dry official docs, not a 2-hour YouTube tutorial that skims everything. **The real journey**: first learn to *talk* to Claude (without writing a single line of code), then — only when the method is solid — move to Python and tools.

That's the order I actually followed during my first 6 weeks. Other tutorials make you start with the API. I start with the **discipline of thought**.

## What I already run (and which isn't open source)

- **~104,000 lines of Python** in production, added in a few months
- **4 business systems** orchestrated by Claude, on **a single server under 5€/month**
- **4 MCP servers** in parallel (medical practice, stock valuation, finances, R&D)
- **Defense-in-depth**: 4 separated Claude roles with safeguards preventing the agent from touching prod by accident
- **Versioned methodology charter** across 228 iterations, separated from code, enforced by `AssertionError` citing sections
- **Medical pipeline**: insurance dossier handling — OCR, patient identification, PDF assembly, WhatsApp notifications
- **Fundamental stock-valuation platform**: 7 archetypes × 68 parameters, 319 passing tests
- **30 orchestrated cron jobs**, automated supervision, medico-legal audit logs per domain
- **claude-agent-sdk** with `@tool` + `can_use_tool` callback for human-in-the-loop validation

None of these systems is open source — they hold sensitive data (patients, accounts). But **the patterns I built along the way will land here, as tutorials**, as they become stable enough to be pedagogically clear.



---

## Essays

Reflections on architecture patterns that emerged from running these systems in production. Less step-by-step, more "here's what broke, here's what fixed it."

- 📖 [**Triple defense in depth for AI agents**](essays/triple-defense-in-depth/) (May 2026) — How to keep Claude away from production data through horizontal isolation + vertical ordering + longitudinal traceability. Written after the PocketOS incident of April 2026.

## Tutorials

✅ = published  ·  🚧 = being written

### Part 1 — Talking to Claude (no code)

| # | Tutorial | Folder | Status |
|---|---|---|---|
| **01** | How to talk to Claude so he understands you | [`01-talking-to-claude/`](01-talking-to-claude/) | ✅ |
| **02** | What is an AI agent, really? | [`02-what-is-an-agent/`](02-what-is-an-agent/) | ✅ |
| **03** | Building your first brief (a Claude role) | [`03-your-first-brief/`](03-your-first-brief/) | ✅ |
| **04** | A `CLAUDE.md` for your project | [`04-claude-md/`](04-claude-md/) | ✅ |
| **05** | Your first agent in chat (no code) | [`05-first-agent-in-chat/`](05-first-agent-in-chat/) | ✅ |
| **06** | When and why to move to the API? | [`06-moving-to-the-api/`](06-moving-to-the-api/) | ✅ |

### Part 2 — Building agents in Python

| # | Tutorial | Folder | Status |
|---|---|---|---|
| **07** | Your first Anthropic API call | [`07-first-api-call/`](07-first-api-call/) | ✅ |
| **08** | **The 4 pillars of a production-grade agent** | [`08-the-4-pillars/`](08-the-4-pillars/) | ✅ |

### Part 3 — Giving Claude tools (MCP)

| # | Tutorial | Folder | Status |
|---|---|---|---|
| **09** | Your first MCP server (4 useful tools) | [`09-first-mcp-server/`](09-first-mcp-server/) | ✅ |
| **10** | Running your agent 24/7 with systemd | [`10-systemd-for-your-agent/`](10-systemd-for-your-agent/) | 🚧 |
| **11** | Making your agent speak via Telegram | [`11-telegram-bot/`](11-telegram-bot/) | 🚧 |

### Part 4 — Advanced patterns

| # | Tutorial | Folder | Status |
|---|---|---|---|
| **12** | Tracing every API call cost | [`12-cost-tracker/`](12-cost-tracker/) | 🚧 |
| **13** | Fix "database is locked" in SQLite | [`13-sqlite-locked/`](13-sqlite-locked/) | 🚧 |
| **14** | Versioning `/etc/nginx` with Git | [`14-nginx-in-git/`](14-nginx-in-git/) | 🚧 |
| **15** | URL screenshots from your agent | [`15-url-screenshot/`](15-url-screenshot/) | 🚧 |
| **16** | Free web search from your agent | [`16-web-search/`](16-web-search/) | 🚧 |
| **17** | Weekly digest of YouTube videos | [`17-youtube-digest/`](17-youtube-digest/) | 🚧 |
| **18** | Triple defense in depth for AI agents | [`18-defense-in-depth/`](18-defense-in-depth/) | 🚧 |

## Who it's for

- **Doctors, lawyers, teachers, accountants, freelancers** who keep seeing "AI agent" everywhere without knowing what it actually means
- **Junior developers** who want to understand Claude beyond chat
- People who tried n8n or Make and want to move to Python code
- The curious who aren't afraid to copy-paste 30 lines of Python
- **Experienced devs** who want a concise reference to share with junior colleagues

## Who it's NOT for

- LLM experts looking for advanced techniques (RAG, fine-tuning, etc.)
- People who want a turnkey solution without understanding anything
- Pure Python beginners who don't know how to install Python — start with the [official Python tutorial](https://docs.python.org/3/tutorial/index.html) first

## Prerequisites

For **Part 1** (tutorials 01-06):
- A Claude account (free tier is enough to start)
- No technical knowledge needed
- A text editor (any will do)

For **Parts 2-4** (tutorials 07+):
- Python 3.10+ installed
- An Anthropic account with an API key
- A terminal (macOS, Linux, or WSL on Windows)

## Languages

- 🇬🇧 **English** — all published tutorials
- 🇲🇦 **العربية** — planned starting month 5

## License

MIT — do what you want with this code, give feedback if it helped you.

## Contact

- GitHub: [@Sneaky](https://github.com/sneakyluck29)
- LinkedIn: [@Sneaky](https://www.linkedin.com/in/david-whitcomb-5b1b226b)
