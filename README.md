# CV Tailoring Bot (n8n + Telegram + Local LLM)

A Telegram bot that helps me tailor my CV to each job I apply for. I send it a job ad link (or paste the job description), and it compares the job with my CV using a **local LLM running on my own Mac**. It then replies with:

- **Role and match score**, a rough fit out of 10 with a one-line reason
- **Skills to highlight**: which of my projects and skills answer each job requirement
- **Gaps to address**: requirements my CV doesn't show yet, and how to cover them
- **Keywords to mirror**: exact phrases from the job ad to reuse in my CV
- **Cover letter paragraph**: a 120–160 word draft built only from my CV

The model is free and runs locally through Ollama, so my CV is never sent to a cloud AI service.

![Workflow](screenshots/Workflow.png)

![Bot reply](screenshots/Working.png)

## How it works

```
Telegram Trigger → Parse message → Is it a link?
   ├─ true  → Fetch job page → Clean page → Page readable?
   │                                          ├─ true  → Build prompt
   │                                          └─ false → "Please paste the job description"
   └─ false → Pasted job text?
                 ├─ true  → Build prompt
                 └─ false → Help message

Build prompt → Ask LLM (Ollama, Qwen3) → Format reply → Send result (Telegram)
```

| Node | What it does |
|---|---|
| **Parse message** | Ignores messages from anyone except the owner's chat ID, then works out whether the message is a link, a pasted job description (300+ characters), or something else |
| **Fetch job page** | Downloads the job page with a browser User-Agent |
| **Clean page** | Extracts the job description: first from the page's structured `JobPosting` (JSON-LD) data, otherwise by stripping the HTML to plain text |
| **Page readable?** | If the site blocked the bot (LinkedIn, Indeed, Gradcracker), asks the user to paste the text instead |
| **Build prompt** | Combines the job description, my CV and strict instructions. The model may only use facts from the CV and must list missing skills as gaps instead of inventing experience |
| **Ask LLM** | Calls Ollama's `/api/chat` endpoint with `qwen3:8b` (thinking turned off, model unloaded after each reply to free RAM) |
| **Format reply** | Cleans the answer and keeps it within Telegram's 4,096-character limit |

## Why ngrok?

Telegram delivers messages to the bot through a **webhook**: it pushes each message to a public HTTPS URL. n8n runs on `localhost`, which Telegram can't reach, so **ngrok** creates a tunnel from a public address to `localhost:5678`. Ollama doesn't need this, because n8n and Ollama run on the same machine.

## Setup

**Requirements:** Node.js, [n8n](https://n8n.io) (run with `npx n8n`), [Ollama](https://ollama.com), [ngrok](https://ngrok.com), and a Telegram bot token from @BotFather.

1. **Download the model**
   ```bash
   ollama pull qwen3:8b
   ```
2. **Start ngrok** (terminal 1)
   ```bash
   ngrok http 5678
   ```
3. **Start n8n with the ngrok address** (terminal 2)
   ```bash
   WEBHOOK_URL=https://YOUR-NGROK-ADDRESS.ngrok-free.dev/ npx n8n
   ```
4. Open `http://localhost:5678`, then **Import from file** → `cv-tailoring-bot.json`
5. Add your **Telegram credential** to the trigger and the three Telegram send nodes
6. Paste **your own CV** as plain text into the `MY_CV` block in the **Build prompt** node
7. **Lock the bot to yourself:** send the bot any message, open the run in n8n's **Executions** tab, copy the `chatId` from **Parse message**, and put it in `ALLOWED_CHAT_ID`. Messages from anyone else are then silently ignored.
8. **Publish** the workflow and send the bot a job link

## Problems I hit and fixed

- **`ECONNREFUSED ::1:11434`**: n8n turned `localhost` into the IPv6 address `::1`, but Ollama only listens on IPv4. Fixed by using `http://127.0.0.1:11434` in the Ask LLM node.
- **If node always going to "false"**: the comparison value had been entered as an expression (`{{ $json.url }}`) instead of the plain word `url`.
- **Sites that block bots**: LinkedIn, Indeed and Gradcracker return bot-protection pages. The bot detects this and asks for the job description to be pasted instead.
- **RAM on a 16 GB Mac**: switched from `qwen3:14b` to `qwen3:8b` and set `keep_alive: 0`, so the model only uses memory while it's writing a reply.

## Tech stack

n8n · Telegram Bot API · Ollama · Qwen3 8B · JavaScript (n8n Code nodes) · ngrok

## Note

The output is a **first draft**. I always check it and edit the cover letter paragraph in my own words before applying.