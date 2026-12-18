# Telegram AI Agent with Gmail + Google Sheets Tasks

**Status:** Working prototype v2 — Day 1 build, Day 2 task saving added

## Problem
Sending an email or recording a task usually means switching apps and typing everything by hand. A chat assistant that understands a natural-language request and does it for you removes that friction.

But a public bot with real tools is dangerous: anyone who messages it could ask it to send email from the owner's account or write into the owner's sheet.

## Solution
A Telegram bot powered by n8n AI Agents with two access levels, routed by an IF node that checks the sender's Telegram chat ID:

- **Owner path:** the agent has Gmail and Google Sheets tools. It can really send email and save tasks to a sheet (`task | due | priority | status | notes`).
- **Guest path:** a separate agent with no tools at all. If a guest asks to send an email or record a task, it writes the draft in the chat for them to copy.

Incoming message text is cleaned first (trim + collapse repeated spaces) so messy input does not confuse the agent. The security is structural, not just a prompt: the guest agent physically has no sending or saving tool, so no wording trick can make it act.

## How it works

```text
Telegram Trigger -> Clean Data (Edit Fields) -> IF (sender is owner?)
                                                  |-- true  -> Owner Agent (+ Gmail, + Sheets) -> Telegram reply
                                                  |-- false -> Guest Agent (no tools)          -> Telegram reply

Each agent: DeepSeek chat model + Simple Memory (session key = chat ID)
```

1. **Telegram Trigger** receives the user's message.
2. **Clean Data** trims the text and collapses repeated spaces, passing all other fields through so the chat ID survives.
3. **IF** compares `message.chat.id` with the owner's chat ID.
4. The **Owner Agent** understands requests with **DeepSeek**, remembers context, and can call **Gmail** to send email or **Google Sheets** to append a task row — only when explicitly asked.
5. The **Guest Agent** chats and drafts in the conversation, but cannot send or save anything.
6. **Simple Memory** uses the chat ID as its session key, so each user's memory stays separate.

## Demo
Tested live on Telegram:
- Greeting conversation in Arabic works.
- Owner asking the bot to email a specific address works, and the bot confirms after sending.
- Owner asking to record a task saves a clean row to Google Sheets with due date, priority and `new` status; missing details are left empty, never invented.
- Ordinary chat saves nothing; the guest path drafts in chat and writes nothing.

## What I learned
- How an AI Agent node connects a chat model, memory, and tools — and that it only calls a tool when the request calls for it.
- Data cleaning with expressions: `trim()`, collapsing spaces, normalizing case, guarding empty values.
- Edit Fields drops other input fields by default; "Include Other Input Fields: All" keeps the chat ID alive for the IF check.
- Why access control belongs in the workflow structure (IF + separate agents), not only in the system prompt.
- The system prompt goes in System Message; the user prompt stays as the incoming message text.
- A published workflow runs the published version: edits must be saved and re-published before the live bot sees them.

## Next improvements
- Ask for confirmation before sending any email.
- Read tasks back from the sheet on request ("what are my tasks?").
- Error alerts when a tool call fails.
- `workflow.json` is committed with the owner's chat ID replaced by a placeholder; credentials stay as references only, never secret values.
