# Telegram AI Agent

I built an AI agent that listens to Telegram messages and voice notes, understands the intent behind them, and automatically books calendar events, updates GoHighLevel contacts and pipelines, and sends Slack notifications — all without opening a single app manually.

---

## Features

- **Text & Voice Input** — Accepts messages in any format via Telegram
- **AI-Powered Reasoning** — Understands intent and extracts structured data
- **GHL Integration** — Creates contacts, updates pipelines, and triggers workflows
- **Slack Notifications** — Posts summaries and alerts to Slack channels
- **Calendar Automation** — Books and updates Google Calendar events automatically

---

## Architecture

```
Telegram → Webhook → AI Agent → Intent Router
                                  ├── GoHighLevel CRM
                                  ├── Slack
                                  └── Google Calendar
```

---

## Prerequisites

- Python 3.10+
- Telegram Bot Token (via [@BotFather](https://t.me/BotFather))
- GoHighLevel API Key
- Slack Bot Token
- Google Calendar API credentials

---

## Setup

```bash
git clone https://github.com/ranamahmod/telegram-ai-agent.git
cd telegram-ai-agent
pip install -r requirements.txt
cp .env.example .env
# Fill in your credentials in .env
python main.py
```

---

## Environment Variables

| Variable | Description |
|----------|-------------|
| `TELEGRAM_BOT_TOKEN` | Your Telegram bot token |
| `AI_API_KEY` | AI provider API key |
| `GHL_API_KEY` | GoHighLevel API key |
| `GHL_LOCATION_ID` | GHL location ID |
| `SLACK_BOT_TOKEN` | Slack bot OAuth token |
| `SLACK_CHANNEL_ID` | Default Slack channel |
| `GOOGLE_CALENDAR_ID` | Google Calendar ID |

---

## Usage

1. Start the bot with `/start`
2. Send a text or voice message describing an action (e.g., "Book a call with John tomorrow at 3pm")
3. The agent processes it and automatically creates the calendar event, logs the contact in GHL, and posts a Slack summary

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md)

## Security

See [SECURITY.md](SECURITY.md)

## License

[MIT](LICENSE) © 2026 Rana Mahmod
