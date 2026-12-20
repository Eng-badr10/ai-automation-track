# Lead Scoring API

Week 02 project, Day 1: a webhook that receives a lead, cleans it, validates it, and replies with JSON. Later days add an external API call, authentication, AI scoring (HOT / WARM / COLD), saving to Google Sheets with duplicate prevention, and alerts.

## Problem

Leads from a website or form get lost in messy inboxes. A business needs one endpoint that accepts a lead, rejects incomplete or invalid data, and confirms receipt so no lead silently disappears.

## Flow

```text
Webhook (POST, path: Lead-Score-API)
  -> Clean Data (Edit Fields)
  -> Valid Lead (IF)
       true  -> Respond to Webhook: JSON success
       false -> Respond to Webhook: JSON failure
```

- **Webhook** — POST trigger, path `Lead-Score-API`, Respond set to "Using 'Respond to Webhook' Node" so the workflow controls the reply.
- **Clean Data** — builds `Clean_Name`, `Clean_Email`, `Clean_Message` from `$json.body`: trims spaces, collapses repeated spaces, lowercases the email, and defaults missing fields to empty text instead of crashing.
- **Valid Lead** — IF with three AND conditions: name is not empty, email contains `@`, message is not empty.
- **Success reply** — JSON: `{ ok: true, message: 'Lead received', name, email }` with the cleaned values.
- **Failure reply** — JSON: `{ ok: false, error: 'Missing or invalid name, email, or message' }`.

## How to run

1. Import `workflow.json` into n8n.
2. Open the Webhook node, copy the **Test URL**, and click **Listen for test event**.
3. In Postman, send a **POST** to the Test URL with Body → raw → JSON:

```json
{
  "name": "  Ahmed   Samy ",
  "email": "  AHMED@Example.COM ",
  "message": "  I need lead automation  "
}
```

4. Read the response in Postman. The Test URL accepts one request per Listen click, so click Listen again before each test. For real use, publish the workflow and point senders at the Production URL.

## Acceptance tests (all passed)

| Case | Input | Expected | Result |
| --- | --- | --- | --- |
| Valid lead | name, valid email, message | `ok: true`, cleaned name/email returned | Pass |
| Missing email | name and message only | `ok: false` failure JSON, workflow does not crash | Pass |
| Invalid email | email without `@` | `ok: false` failure JSON | Pass |

## What I learned

- **Query vs Body:** data sent in Postman Params arrives under `$json.query` and shows in the URL; data sent in Body raw JSON arrives under `$json.body`. Client data belongs in the Body.
- **Fixed vs Expression:** a Response Body containing `{{ ... }}` must be in Expression mode, otherwise n8n reads it as literal JSON and errors with "Invalid JSON".
- **contains vs equal:** checking an email needs "contains `@`", not "is equal to `@`", which compares the whole email to a single character.
- A webhook workflow does not run from an Execute button; it runs when a request arrives. Postman plays the role of the sending client while testing, the same job an HTTP Request node does inside a workflow.

## Next

Day 2: HTTP Request node calling an external API. Then authentication with credentials, AI lead scoring, Sheets saving with duplicate prevention, and alerts.
