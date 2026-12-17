# Telegram AI Agent with Gmail Tool

**Status:** Working prototype — Day 1 build, owner/guest access added

## Problem
Sending an email usually means opening Gmail, writing the message, and switching apps. A chat assistant that can understand a request in natural language and send the email for you removes that friction.

But a public bot with a Gmail tool is dangerous: anyone who messages it could ask it to send email from the owner's account.

## Solution
A Telegram bot powered by n8n AI Agents with two access levels, routed by an IF node that checks the sender's Telegram chat ID:

- **Owner path:** the agent has Gmail as a tool and can really send email.
- **Guest path:** a separate agent with no Gmail tool at all. If a guest asks to send an email, it writes the draft in the chat for them to copy and send from their own account.

The security is structural, not just a prompt: the guest agent physically has no sending tool, so no wording trick can make it send.

## How it works

```text
Telegram Trigger -> IF (sender is owner?)
                      |-- true  -> Owner Agent (+ Gmail tool) -> Telegram reply
                      |-- false -> Guest Agent (no tools)     -> Telegram reply

Each agent: DeepSeek chat model + Simple Memory (session key = chat ID)
```

1. **Telegram Trigger** receives the user's message.
2. **IF** compares `message.chat.id` with the owner's chat ID.
3. The **Owner Agent** understands requests with **DeepSeek**, remembers context, and can call the **Gmail tool** to send email.
4. The **Guest Agent** chats and drafts emails in the conversation, but cannot send anything.
5. Both paths reply through the same Telegram node.
6. **Simple Memory** uses the chat ID as its session key, so each user's memory stays separate.

## Demo
Tested live on Telegram:
- Greeting conversation in Arabic works.
- Owner asking the bot to email a specific address works, and the bot confirms after sending.
- Follow-up conversation keeps context through memory.
- Guest path drafts the email in chat instead of sending.

## What I learned
- How an AI Agent node connects a chat model, memory, and tools.
- How to give an agent a real tool (Gmail) instead of only generating text.
- How a Telegram trigger and response node form a complete chat loop.
- Why access control belongs in the workflow structure (IF + separate agents), not only in the system prompt.
- The system prompt goes in System Message; the user prompt stays as the incoming message text, otherwise the model replies to the instructions themselves.
- A published Telegram workflow cannot also listen for test executions; test by messaging the bot, or unpublish first.

## Next improvements
- Ask for confirmation before sending any email.
- Add error handling for failed email sends.
- Commit `workflow.json` with the owner's chat ID replaced by a placeholder (credentials stay as references only, never secret values).
