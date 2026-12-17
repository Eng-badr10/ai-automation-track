# Telegram AI Agent with Gmail Tool

**Status:** Working prototype — Day 1 build

## Problem
Sending an email usually means opening Gmail, writing the message, and switching apps. A chat assistant that can understand a request in natural language and send the email for you removes that friction.

## Solution
A Telegram bot powered by an n8n AI Agent. The user chats with the bot in Arabic, the agent replies conversationally, remembers the conversation, and can use Gmail as a tool to send an email when asked.

## How it works

```text
Telegram Trigger -> AI Agent -> Telegram (AI response)
                       |
                       +-- Chat Model: DeepSeek
                       +-- Memory: Simple Memory
                       +-- Tool: Gmail (send message)
```

1. **Telegram Trigger** receives the user's message.
2. **AI Agent** understands the request using the **DeepSeek** chat model.
3. **Simple Memory** keeps conversation context between messages.
4. When the user asks to send an email, the agent calls the **Gmail tool**.
5. The agent's reply is sent back through **Telegram**.

## Demo
Tested live on Telegram:
- Greeting conversation in Arabic works.
- Asking the bot to email a specific address with a custom message works, and the bot confirms after sending.
- Follow-up conversation keeps context through memory.

## What I learned
- How an AI Agent node connects a chat model, memory, and tools.
- How to give an agent a real tool (Gmail) instead of only generating text.
- How a Telegram trigger and response node form a complete chat loop.

## Next improvements
- Restrict the bot to my own Telegram chat ID so only I can trigger emails.
- Ask for confirmation before sending any email.
- Add a clear system prompt defining the assistant's role and reply language.
- Add error handling for failed email sends.
- Export and commit `workflow.json` (credentials stay as references only, never secret values).
