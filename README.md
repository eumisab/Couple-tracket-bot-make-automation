# Couple Tracker Bot

A personal automation project built with Make.com — a Telegram bot that helps couples log shared expenses, a watchlist, and places to eat, with an AI-generated monthly recap delivered straight to the chat.

This project demonstrates end-to-end automation design: webhook-driven trigger handling, AI-powered intent parsing, conditional routing, Google Sheets as a lightweight database, and scheduled summarization — all wired together without writing a single line of backend code.

---

## Overview

Most shared tracking apps require both people to open an app, navigate to the right section, and fill out a form. This bot removes all that friction. You just message it naturally — *"spent 350 on groceries"* or *"add Dune 2 to the watchlist"* — and Gemini AI figures out the rest.

At the end of the month, a second scenario runs automatically and sends a recap of everything logged: spending summary, what you watched, and places you visited or want to try.

---

## Architecture

```
Telegram Message
      │
      ▼
Make.com (Webhook Trigger)
      │
      ▼
Gemini Pro — Parse intent & extract structured data
      │
      ▼
JSON Parser — Clean structured output
      │
      ▼
Router — Classify into category
      ├── Expenses      → Google Sheets (Expenses tab)
      ├── Watchlist     → Google Sheets (Watchlist tab)
      └── Places to eat → Google Sheets (Places to eat tab)
                                │
                                ▼
                     Telegram — Confirm to user

─────────── Monthly Recap (Scheduled) ───────────

Google Sheets (all tabs) → Text Aggregator
      │
      ▼
Gemini Pro — Summarize the month
      │
      ▼
Google Sheets (Monthly recap tab) — Archive summary
      │
      ▼
Telegram — Send recap to chat
```

---

## Tech Stack

| Layer | Tool |
|---|---|
| Automation platform | Make.com |
| Messaging interface | Telegram Bot API |
| AI / NLP | Gemini Pro |
| Data storage | Google Sheets |

---

## Blueprints

| File | Scenario |
|---|---|
| `Couple_tracker_blueprint.json` | Main bot — real-time message handling and routing |
| `Couple_Monthly_Recap_Tracker_blueprint.json` | Scheduled monthly recap generator |

---

## Setup

### Prerequisites

- Make.com account
- Telegram bot token (via [@BotFather](https://t.me/BotFather))
- Google Sheets spreadsheet with tabs: `Expenses`, `Watchlist`, `Places to eat`, `Monthly recap`
- Gemini AI module connected in Make.com

### Import

1. In Make.com, go to **Scenarios** → **Create a new scenario**
2. Click the **three-dot menu** → **Import Blueprint**
3. Import `Couple_tracker_blueprint.json`
4. Repeat for `Couple_Monthly_Recap_Tracker_blueprint.json`

### Configuration

After importing, reconnect the following modules:

| Module | What to set |
|---|---|
| Telegram: Watch Updates | Your bot token |
| Telegram: Send Reply Message | Bot token + `YOUR_TELEGRAM_CHAT_ID` |
| Google Sheets (all) | Your Google account + `YOUR_SPREADSHEET_ID` |
| Gemini AI | Your Gemini API credentials |

> **Spreadsheet ID** — found in your Google Sheets URL:  
> `https://docs.google.com/spreadsheets/d/YOUR_SPREADSHEET_ID/edit`

> **Telegram Chat ID** — add [@userinfobot](https://t.me/userinfobot) to your group to retrieve it.

### Scheduling the Monthly Recap

Set the recap scenario to run on a schedule (e.g., 1st of each month, 9:00 AM) via Make.com's built-in scheduling settings.

---

## Spreadsheet Structure

**Expenses** — `Date | Category | Amount | Description`  
**Watchlist** — `Date | Title | Type | Added By`  
**Places to eat** — `Date | Place | Cuisine | Added By`  
**Monthly recap** — `Month | Summary`

---

## What I Built This For

This started as a practical tool for personal use, but it ended up being a solid exercise in designing a full automation pipeline from scratch — handling unstructured natural language input, structuring AI output reliably, and routing it cleanly across multiple destinations.

The two-scenario architecture (real-time bot + scheduled recap) also reflects how I think about automation design: keeping concerns separated and each scenario focused on one job.

---

## License

MIT
