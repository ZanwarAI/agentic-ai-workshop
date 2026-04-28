---
description: Quick research helper that runs three web queries on a topic and synthesizes findings
triggers:
  - research
  - look into
  - find out about
---

# Research Helper Skill

A simple example of a Claude Code skill. Skills are reusable instruction sets the agent loads when triggered.

## Steps
1. Take the user's research topic
2. Run 3 distinct web search queries (use varied phrasings — semantic search rewards diversity)
3. Read the top 3 results from each
4. Synthesize a 4-5 bullet summary with sources
5. Save findings to a topic file in the current project

## Notes
This is a teaching example. In production you'd add error handling, caching, and source-quality filters.
