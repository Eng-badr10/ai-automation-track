# AI Automation Track

Daily n8n workflows I build while learning AI automation. Every workflow lives in its own folder with the problem it solves, the solution, and a short demo, so each one can be read on its own.

## Workflow index

One row per workflow, filled in as I go. The first row is an example of the format, not a real workflow; replace it.

| Week | Workflow | Problem it solves | Demo |
| --- | --- | --- | --- |
| Week 01 | *Example* — Gmail attachment to Drive | Attachments arrive by email and get lost; this saves each PDF attachment to a Drive folder automatically | *Example link* |
|  |  |  |  |
|  |  |  |  |

## Folder layout

Each workflow gets its own folder inside its week:

    week-01/
      my-workflow/
        workflow.json
        README.md

- `workflow.json` is the workflow exported from n8n.
- `README.md` is the write-up for that workflow: problem, solution, how it works, demo link, what I learned, and the errors I hit.

See [week-01/README.md](week-01/README.md) for the template.

## Credentials and private data

No API keys, credentials or real client data are ever committed here. An exported n8n workflow JSON carries credential references only, never secret values. `.env` files, key files, credentials and anything in a secrets folder are git-ignored.
