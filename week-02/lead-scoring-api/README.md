# Lead Scoring API

Week 02 project: a webhook that receives a lead, cleans it, validates it, and replies with JSON (Day 1), plus an HTTP Request workflow that calls an external API, extracts clean fields, and formats them with an AI Agent (Day 2). Later days add authentication, AI scoring (HOT / WARM / COLD), saving to Google Sheets with duplicate prevention, and alerts.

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

## Day 2: HTTP Request to an external API

Day 1 was receiving: a webhook waits to be called. Day 2 is the other direction: the workflow calls an external API itself.

```text
HTTP Request (GET https://dummyjson.com/users/1)
  -> Clean_Data (Edit Fields)
  -> AI Agent (formats the fields into a readable summary)
```

- **HTTP Request** — GET, no authentication. The `/users/1` part is a path parameter: it identifies which user to fetch. Changing it to `/users/2` returns a different user, which proves the workflow reads the live response instead of hardcoded values.
- **Clean_Data** — extracts only the fields that matter from the large JSON response: `Lead_Name` (first + last name joined), `Lead_Email` (trimmed and lowercased), `Company` and `City` (read from nested objects with `?.` so a missing object returns empty text instead of crashing), and `Phone`. Include Other Input Fields stays off, so the output is exactly these clean fields.
- **AI Agent** — receives the five clean fields as its user message; the system message asks it to organize them into a simple, readable summary. Instructions live in the system message, data lives in the user message.

The Day 2 workflow is in `day2-http-test.json`. Import it, connect your own OpenRouter credential to the chat model node, and run it. Then change the URL to `/users/2` and run again: the name, company, and city must change on their own.

### Day 2 acceptance tests (all passed)

| Case | Input | Expected | Result |
| --- | --- | --- | --- |
| User 1 | `GET /users/1` | Emily Johnson, emily.johnson@x.dummyjson.com, Dooley, Kozey and Cronin, Phoenix | Pass |
| User 2 | `GET /users/2` | Michael Williams, Spinka - Dickinson, Houston | Pass |
| User 3 | `GET /users/3` | Fields change again, agent summary follows | Pass |

### What I learned on Day 2

- **Direction matters:** a webhook waits to be called; an HTTP Request node calls out. Postman outside a workflow and an HTTP Request node inside one do the same job.
- **GET vs POST:** GET asks for data, POST sends data to be stored or processed.
- **The URL shape comes from the API documentation**, not from guessing: `/users/2` is a path parameter, `?q=emily` is a query parameter, and each service documents its own endpoints.
- **Nested JSON:** `company.name` and `address.city` are read by walking into the object; `?.` and `?? ''` keep a missing field from crashing the workflow.
- **Status codes are a shared standard:** 200 success, 400 bad request, 404 not found. You choose the right one; you do not invent numbers.


## Next

Day 3: authentication with an API key stored as a credential (OpenWeatherMap), never exposed in the URL or the export. Then AI lead scoring, Sheets saving with duplicate prevention, and alerts.
