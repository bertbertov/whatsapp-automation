# whatsapp-automation

WhatsApp automation with Baileys: outreach sequences, AI responder, message deduplication, and operational alerts.

## What It Does

- Multi-step outreach sequences with configurable delays and templates
- Message deduplication to prevent sending the same message twice
- AI-powered response classification (interested / rejected / auto-reply)
- Session persistence across restarts (no re-scanning QR codes)
- Rate limiting to avoid WhatsApp bans (20 new conversations/day)
- Ops alerting: receive WhatsApp notifications from trading bots and watchdog
- Template message system with variable substitution

## Production Stats

| Metric | Value |
|--------|-------|
| Messages sent daily | 50-100 |
| New conversations per day | 15-20 (staying under ban limit) |
| Delivery rate | ~85% |
| Response rate | ~12% |
| Session uptime | 99%+ (with persistence) |
| Alert delivery latency | <5 seconds |

## Architecture

```
Baileys WhatsApp Client
    |
    ├── Outreach Engine
    |   ├── Sequence manager (day 0, 2, 5, 10)
    |   ├── Template renderer ({name}, {city}, {business})
    |   ├── Rate limiter (20 new convos/day)
    |   └── Dedup check (SQLite: sent_messages)
    |
    ├── Incoming Handler
    |   ├── AI classifier (Gemini) → route response
    |   ├── Auto-reply for common questions
    |   └── Escalation to human for "interested"
    |
    └── Alert Receiver
        ├── POST /send endpoint (FastAPI)
        ├── Trading bot alerts
        ├── Watchdog alerts
        └── n8n workflow notifications
```

## Tech Stack

- **WhatsApp**: Baileys (Node.js WhatsApp Web API)
- **Server**: Express.js + REST API
- **AI Classification**: Gemini 2.0 Flash
- **Storage**: SQLite (message log, dedup, sequences)
- **Rate Limiting**: Custom token bucket per number
- **Infrastructure**: systemd service on VPS

## Installation

```bash
claude skill install bertbertov/whatsapp-automation
```

## Key Lessons Learned

1. **20 new conversations per day per number**: This is the hard limit before WhatsApp flags your account. Respect it.
2. **Session persistence saves you from QR hell**: Store auth state in a file. Without it, every restart means re-scanning QR code.
3. **Message dedup is non-negotiable**: n8n can trigger the same webhook twice. Without dedup, your leads get the same message twice and you look like spam.
4. **WhatsApp > email for ops alerts**: You actually check WhatsApp within minutes. Email alerts sit unread for hours.
5. **Typing indicators make you look human**: Send a 2-3 second typing indicator before each message. It dramatically reduces the "bot spam" perception.

## Related Skills

- [n8n-lead-generation](https://github.com/bertbertov/n8n-lead-generation) — The pipeline that feeds this
- [vps-production-ops](https://github.com/bertbertov/vps-production-ops) — Where this runs

## Author

**Albert Kamalov** — [LinkedIn](https://linkedin.com/in/albertkamalov) | [GitHub](https://github.com/bertbertov)
