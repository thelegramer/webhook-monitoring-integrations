# Webhook Monitoring Integrations 🔔

Lightweight, zero-dependency **Python** scripts designed to send formatted infrastructure, server, and ITSM alerts directly to **Telegram** (easily adaptable to Discord, Slack, or GLPI/Zabbix webhooks).

## Contents

| Script | Description |
| :--- | :--- |
| `telegram_alert.py` | Sends structured HTML-formatted alert messages via the Telegram Bot API using environment variables. |

## Quick Usage

1. Set your bot credentials as environment variables:
```bash
export TELEGRAM_BOT_TOKEN="your_bot_token_here"
export TELEGRAM_CHAT_ID="your_chat_id_here"
