# Agentic AI Workshop

> Materials from a workshop teaching ~300 college students how to use Claude Code as an autonomous coding agent.

Held at a university in spring 2026. Public marker that the event happened — see the [event page on Luma](https://luma.com/197h1vae) for date, location, and attendee count.

## What this is

A two-hour, hands-on session that walked beginners through Claude Code — from "open the terminal" to "your agent ran for 30 minutes and shipped something real." Most attendees had never written a line of code; many left with a working personal-AI scaffold on their laptop.

## What was taught

| Section | What attendees built |
|---------|----------------------|
| **Setup** | Install Claude Code, point it at a project, watch the agent loop run |
| **Slash commands** | Write your own `/start` command — what does the agent do every morning? |
| **Skills** | Reusable instruction sets the agent loads when triggered (e.g. "draft email", "research") |
| **MCP servers** | Wire Gmail, Calendar, Notion, etc. — give the agent tools, not just text |
| **Sub-agents** | Parallelize independent work; keep the main context window clean |
| **Hooks** | Make the harness do something on every tool call (commit, log, alert) |
| **Going autonomous** | Let Claude run >30 min on a real task — and learn what makes that work vs fail |

The session emphasized one idea: **agentic AI isn't a chatbot — it's a wrapper around your real tools.** Most "AI assistants" are wrappers around chat. Claude Code is a wrapper around your filesystem, your Git, your APIs, and (via MCP) anything else you give it.

## Repo layout

```
agentic-ai-workshop/
├── README.md            you are here
├── examples/            small example skill files used in the session
├── slides/              not included publicly — see note below
└── .gitignore
```

## For attendees

If you were at the workshop and want the slide deck or recording, contact the speaker directly — links on their GitHub profile.

## For everyone else

This repo is mostly a public marker that the event happened. To learn Claude Code, start at the [official docs](https://docs.claude.com/en/docs/claude-code).

## License

MIT.
