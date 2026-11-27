---
name: knowledge-gaps
description: Find questions a Chatko agent could not answer in recent conversations, and add knowledge for them with the owner's answers and approval.
argument-hint: "[agent name]"
disable-model-invocation: true
---

Run the "Knowledge gaps" workflow of the `chatko` skill for the agent named in $ARGUMENTS (if none is named and there are several agents, ask which one). Never invent the answers: ask the owner for them, and show each text before adding it. Reply in the language the user writes in.
