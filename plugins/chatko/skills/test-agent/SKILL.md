---
name: test-agent
description: Test how a Chatko agent answers - realistic customer questions, each answer checked and marked, with a fix for each problem.
argument-hint: "[agent name] [questions...]"
disable-model-invocation: true
---

Run the "Test the agent" workflow of the `chatko` skill. $ARGUMENTS may name the agent and may include the questions to ask; otherwise propose 3 to 8 questions and confirm them first. Every question is a real conversation that counts toward the plan. Reply in the language the user writes in.
