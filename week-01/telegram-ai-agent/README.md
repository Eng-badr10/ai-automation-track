# Telegram AI Agent with Gmail + Google Sheets Tasks

**Status:** Working prototype v3 — Day 1 build, Day 2 task saving, Day 3 task listing, validation, duplicate prevention and error alerts

## Problem
Sending an email or recording a task usually means switching apps and typing everything by hand. A chat assistant that understands a natural-language request and does it for you removes that friction.

But a public bot with real tools is dangerous: anyone who messages it could ask it to send email from the owner's account or write into the owner's sheet. And a bot that fails silently, saves duplicates, or chokes on a sticker is not ready for a client.

## Solution
A Telegram bot powered by n8n AI Agents with two access levels, routed by an IF node that checks the sender's Telegram chat ID:

- **Owner path:** the agent has Gmail and Google Sheets tools. It can really send email, save tasks to a sheet (`task | due | priority | status | notes`), and list saved tasks on request.
- **Guest path:** a separate agent with no tools at all. If a guest asks to send an email or record a task, it writes the draft in the chat for them to copy.

Incoming message text is cleaned first (trim + collapse repeated spaces). A validation IF then rejects empty messages (for example a sticker or photo with no text) with a clear reply instead of letting the agent guess. Before saving a task, the owner agent reads the sheet and refuses duplicates, telling the owner the task is already recorded. A separate **Error Alerts** workflow (`error-alerts.json`) starts with an Error Trigger and messages the owner on Telegram with the failing workflow, the error reason, the node that failed, and a link to the execution.

The security is structural, not just a prompt: the guest agent physically has no sending, saving, or reading tool, so no wording trick can make it act.

## How it works

```text
Telegram Trigger -> Clean Data (Edit Fields) -> Valid Message? (IF text not empty)
                                                  |-- false -> Telegram reply: message is empty
                                                  |-- true  -> IF (sender is owner?)
                                                                 |-- true  -> Owner Agent (+ Gmail, + Sheets save/list) -> Telegram reply
                                                                 |-- false -> Guest Agent (no tools)                     -> Telegram reply

Error Alerts workflow: Error Trigger -> Telegram message to owner (workflow, reason, node, execution link)
Each agent: DeepSeek chat model + Simple Memory (session key = chat ID)
```

1. **Telegram Trigger** receives the user's message.
2. **Clean Data** trims the text and collapses repeated spaces, passing all other fields through so the chat ID survives.
3. **Valid Message?** rejects empty text (sticker/photo with no caption) with a clear reply; nothing is saved.
4. **IF** compares `message.chat.id` with the owner's chat ID.
5. The **Owner Agent** understands requests with **DeepSeek**, remembers context, and can call **Gmail** to send email, **Google Sheets** to append a task row, or **Get Tasks** to list rows with status `new` — only when explicitly asked. Before saving, it checks existing tasks and refuses duplicates.
6. The **Guest Agent** chats and drafts in the conversation, but cannot send, save, or read anything.
7. **Simple Memory** uses the chat ID as its session key, so each user's memory stays separate.
8. **Error Alerts** is linked as the project's error workflow in Settings, so a failure notifies the owner instead of failing silently.

## Demo
Tested live on Telegram:
- Greeting conversation in Arabic works.
- Owner asking the bot to email a specific address works, and the bot confirms after sending.
- Owner asking to record a task saves a clean row to Google Sheets with due date, priority and `new` status; missing details are left empty, never invented.
- Owner asking "what are my tasks?" lists the saved `new` tasks.
- Sending the same task again is refused with a notice that it is already recorded; the sheet does not gain a duplicate row.
- Sending a sticker gets a clear "message is empty" reply and saves nothing.
- Ordinary chat saves nothing; the guest path drafts in chat and writes nothing.
- Breaking a copy of the project on purpose delivered an error alert to the owner with the failure reason.

## What I learned
- How an AI Agent node connects a chat model, memory, and tools — and that it only calls a tool when the request calls for it.
- Data cleaning with expressions: `trim()`, collapsing spaces, normalizing case, guarding empty values.
- Edit Fields drops other input fields by default; "Include Other Input Fields: All" keeps the chat ID alive for the IF check.
- Why access control belongs in the workflow structure (IF + separate agents), not only in the system prompt.
- The system prompt goes in System Message; the user prompt stays as the incoming message text.
- A published workflow runs the published version: edits must be saved and re-published before the live bot sees them.
- Validation (bad input) and error handling (system failure) are different problems: an IF guard for the first, an Error Trigger workflow for the second.
- Duplicate checks by the agent understand meaning, not just exact text — powerful, but not deterministic like a code check.

## Next improvements
- Ask for confirmation before sending any email.
- Mark tasks as done from chat.
- `workflow.json` and `error-alerts.json` are committed with the owner's chat ID replaced by a placeholder; credentials stay as references only, never secret values.
