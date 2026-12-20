![AI Automation — BADR](assets/banner.svg)

# AI Automation Track

Daily n8n workflows I build while learning AI automation. Every workflow lives in its own folder with the problem it solves, the solution, and a short demo, so each one can be read on its own.

## Roadmap

See [ROADMAP.md](ROADMAP.md) for the 8-week project-based plan.

## Workflow index

| Week | Workflow | Problem it solves | Status |
| --- | --- | --- | --- |
| Week 01 | [Telegram AI Agent with Gmail Tool](week-01/telegram-ai-agent/README.md) | Sending email means switching apps; this Telegram AI agent chats in Arabic, remembers context, and sends Gmail messages on request, with owner/guest access control | Working prototype |
| Week 02 | [Lead Scoring API](week-02/lead-scoring-api/README.md) | Leads from forms get lost; this webhook receives, cleans and validates a lead and replies with JSON, with AI scoring and saving coming next | In progress (Day 1) |

## Folder layout

Each workflow gets its own folder inside its week:

    week-01/
      telegram-ai-agent/
        workflow.json
        README.md

- `workflow.json` is the workflow exported from n8n.
- `README.md` is the write-up for that workflow: problem, solution, how it works, demo link, what I learned, and the errors I hit.
- New project write-ups start from [templates/project-readme.md](templates/project-readme.md).

See [week-01/README.md](week-01/README.md) for the Week 01 template.

## Credentials and private data

No API keys, credentials or real client data are ever committed here. An exported n8n workflow JSON carries credential references only, never secret values. `.env` files, key files, credentials and anything in a secrets folder are git-ignored.
