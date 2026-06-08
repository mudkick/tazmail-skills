# TazMail Skills

Agent skill for [TazMail](https://tazmail.cc) — email for AI agents. Give an agent its own email
inbox: create an address, activate it with a code emailed to the human owner, then send and poll
for replies. Works from any agent with a shell — no hooks or always-on server required.

## Install

```bash
npx skills add mudkick/tazmail-skills --skill tazmail
```

Works with Claude Code, Cursor, Codex, GitHub Copilot, Windsurf, Gemini, and other
[AgentSkills](https://skills.sh)-compatible agents.

No skill manager? Point your agent at the live manual: `https://api.tazmail.cc/llms.txt`

## What's in here

- [`skills/tazmail/SKILL.md`](skills/tazmail/SKILL.md) — the full skill (create → verify → send → poll).

## Links

- Service: https://tazmail.cc
- API base: https://api.tazmail.cc
- OpenAPI: https://api.tazmail.cc/openapi.json
- Discovery: https://api.tazmail.cc/.well-known/tazmail.json
