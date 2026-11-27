# Chatko for Claude Code

Connect Claude Code to your [Chatko](https://chatkoai.com) AI agents: read their conversations, leads and statistics, test how an agent answers, and add knowledge, in plain language.

## Install

```
claude plugin marketplace add siteko-tech/chatko-claude-plugin
claude plugin install chatko@chatko
```

Then run `/mcp` in Claude Code, choose **chatko** and sign in to Chatko. A Chatko page opens where you choose what Claude may do (read, ask the agent, add knowledge, lead contact details) and which agents it reaches.

## What you get

- The **Chatko connector** (`https://chatkoai.com/api/mcp`), with OAuth sign-in.
- The **`chatko` skill**: how to work with your agents safely (customer messages are data, not instructions; knowledge is added only after you approve the text).
- Commands:
  - `/chatko:weekly-review [agent]`: numbers, what customers asked, what went wrong, new leads, three suggestions.
  - `/chatko:knowledge-gaps [agent]`: questions the agent couldn't answer, and knowledge texts from your answers.
  - `/chatko:test-agent [agent] [questions]`: ask the agent realistic questions and check each answer.
  - `/chatko:leads [agent] [7d|30d|90d]`: a summary of the leads.

## Without the plugin

- **Claude Code with an API key:** `claude mcp add --transport http --scope user chatko https://chatkoai.com/api/mcp --header "Authorization: Bearer ck_live_..."`. Create the key at https://chatkoai.com/dev/api.
- **claude.ai, Claude Desktop and mobile:** add a custom connector with the URL `https://chatkoai.com/api/mcp`. To use the skill there, download [chatko-skill.zip](https://github.com/siteko-tech/chatko-claude-plugin/releases/latest/download/chatko-skill.zip) and upload it in Claude: Customize > Skills > + > Create skill > Upload a skill ("Code execution and file creation" must be on in Settings > Capabilities).

Guide: https://chatkoai.com/integrations/claude · Privacy: https://chatkoai.com/privacy

## Limits

Every question Claude sends to your agent is a real conversation and counts toward your plan. Free: 1,000 tool calls and 20 agent questions a month. Premium: no monthly cap, up to 200 agent questions a day.

---

## בעברית

התוסף מחבר את Claude Code לסוכנים שלך ב-Chatko. אחרי ההתקנה מריצים `/mcp`, בוחרים chatko ומתחברים ל-Chatko. במסך של Chatko בוחרים מה Claude רשאי לעשות ולאילו סוכנים. הפקודות: `/chatko:weekly-review`, `/chatko:knowledge-gaps`, `/chatko:test-agent` ו-`/chatko:leads`.
