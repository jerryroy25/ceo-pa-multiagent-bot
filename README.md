# CEO PA Multi-Agent Telegram Bot
### Your AI Chief of Staff — Built Into Telegram

> **Built once. Used forever.** — Built by [JeRoy | The Instructional Architect](https://linkedin.com/in/jerryogahroy)

---

## Overview

The CEO PA Multi-Agent Telegram Bot is a fully operational AI-powered personal assistant deployed directly inside Telegram. It acts as a central command hub for CEOs and senior founders — managing email, calendar, tasks, team projects, research, and content creation through natural language messages, voice notes, images, and file attachments sent to a single Telegram chat.

This is not a chatbot that answers questions. It is a working AI chief of staff — one that takes real actions in real tools, on demand and on schedule.

**Category:** Executive Productivity / AI Operations
**Platform:** n8n + Telegram + GPT-4o + Claude Opus 4.5 + Perplexity + Google Workspace
**Size:** Custom (15+ agents and tools)
**Version:** v1.0

---

## Architecture

**1 Manager Agent** orchestrates **6 specialized sub-agents:**

| Sub-Agent | Model | Capabilities |
|-----------|-------|-------------|
| Email Agent | GPT-4o Mini | Send, draft, reply, retrieve, label Gmail |
| Calendar Agent | GPT-4.1-mini | Create, update, delete Google Calendar events |
| Task Manager | GPT-4.1-mini | Create, complete, delete Google Tasks |
| Project Management | GPT-4.1-mini | Read/write Company & Client task sheets |
| Research Agent | Claude Opus 4.5 | Web search (SerpAPI), Wolfram Alpha, Wikipedia |
| Content Creation | Claude Sonnet 4.5 | Blog posts with Perplexity live research |

---

## How It Works

1. **Trigger** — User sends text, voice note, photo, or document to Telegram bot
2. **Input Processing** — Voice notes transcribed (Whisper), images analyzed (GPT-4o Vision)
3. **Manager Agent** — Determines which sub-agents to call and in what order
4. **Sub-Agent Execution** — Actions taken in Gmail, Calendar, Tasks, Sheets, or web
5. **Memory** — Self-learning agent stores important facts to Google Sheets memory DB
6. **Response** — Unified answer delivered back to Telegram

**Proactive Routines:**
- 8:00 AM daily: Morning briefing (schedule + tasks + emails + news)
- 8:00 AM Monday: Auto-generated team follow-up emails from project sheet data

---

## Demo

📹 [Watch the Demo Video](https://drive.google.com/drive/folders/15uxDVtpZNOiKEkX8Adwem0bAle8y0BBn)

---

## Tools Required

| Tool | Purpose | Cost |
|------|---------|------|
| n8n | Workflow orchestration | Free / $20+/mo |
| Telegram Bot API | User interface | Free |
| OpenAI API | GPT-4o, GPT-4.1-mini, Whisper | Pay-per-use |
| OpenRouter | Claude Opus 4.5, Claude Sonnet 4.5, Perplexity Sonar Pro | Pay-per-use |
| Google Workspace | Gmail, Calendar, Tasks, Sheets | Free |
| SerpAPI | Web search for Research Agent | Free tier / $50+/mo |
| Wolfram Alpha | Math & scientific queries | Free tier |

**Estimated monthly API cost:** ~$80–$150

---

## Setup Requirements

- n8n instance (self-hosted recommended for production)
- Telegram Bot Token from @BotFather
- OpenAI API key (GPT-4o, GPT-4.1-mini, Whisper)
- OpenRouter API key (Claude Opus 4.5, Claude Sonnet 4.5, Perplexity Sonar Pro)
- Google OAuth2 (covers Gmail, Calendar, Tasks, Sheets)
- SerpAPI key + Wolfram Alpha App ID
- Google Sheets: Memory DB, Project tracker (Company + Client tabs), Contacts sheet

---

## Deployment Time

| Scenario | Time |
|----------|------|
| Clean import + credential setup | 3–5 days |
| Full custom deployment | 1–2 weeks |
| Ongoing maintenance | 2–4 hours/month |

---

## Value Proposition

| Metric | Value |
|--------|-------|
| Daily admin time saved | 1.5 hours/day |
| Monthly hours reclaimed | 33 hours |
| Monthly value at $50/hr | $1,650 |
| Monthly API costs | ~$80–$150 |
| Monthly net value | ~$1,500–$1,570 |
| 12-month net ROI (after build) | $10,000–$16,000+ |

---

## Pricing

| Model | Price |
|-------|-------|
| One-Time Project | $3,000–$8,000 |
| Retainer (recommended) | $1,500–$2,500/month |
| Productized Template | $800–$1,200 |

---

## Known Limitations

- Telegram-only interface in v1.0
- Single-user by default
- Email Agent sends immediately unless told to draft
- Memory stored in flat Google Sheets — vector DB recommended at scale
- Heavy usage requires self-hosted n8n (cloud execution limits apply)

---

## Repo Structure

```
ceo-pa-multiagent-bot/
├── workflow/        # n8n main workflow + sub-workflows
├── screenshots/     # Workflow canvas screenshots
├── demo/            # Demo video link
└── README.md
```

---

## Version History

| Version | Notes |
|---------|-------|
| v1.0 | Manager Agent + 6 Sub-Agents, 3 triggers, voice/image/text/doc input, daily briefing, Monday follow-ups, memory |
| v1.1 (planned) | WhatsApp interface, Pinecone/Supabase vector memory, CRM integration |

---

*Built by [JeRoy | The Instructional Architect](https://linkedin.com/in/jerryogahroy) — Complex in. Simple out.*