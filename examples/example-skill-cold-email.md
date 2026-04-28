---
description: Drafts a personalized cold email given a target name + company
triggers:
  - cold email
  - draft email
---

# Cold Email Drafter Skill (Teaching Example)

Demonstrates how a skill chains multiple tools: web search → context gathering → draft generation → save.

## Steps
1. Accept a target name + company
2. Search the web for the person's recent activity (publications, talks, news)
3. Draft a 3-sentence cold email — no banned phrases, no fluff
4. Save the draft to a local file for the user to review

## Notes
Real production version connects to Apollo MCP for verified emails and Gmail MCP for draft creation. This file is just the teaching scaffold.
