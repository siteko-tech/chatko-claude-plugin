---
name: leads
description: Summarize the leads Chatko agents collected - how many, from which channels, the trend, and what they wanted.
argument-hint: "[agent name] [7d|30d|90d]"
disable-model-invocation: true
---

Run the "Leads summary" workflow of the `chatko` skill for the agent and period in $ARGUMENTS (default: all agents, 30 days). Don't list phone numbers or emails unless the user asks for them. Reply in the language the user writes in.
