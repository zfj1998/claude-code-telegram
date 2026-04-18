# Setup Guide for Claude Code Telegram Bot

This guide is written for Claude Code agents deploying this project from scratch on a Linux server.

## Prerequisites

- Python 3.10+
- [Poetry](https://python-poetry.org/docs/#installation)
- A Telegram bot token (from [@BotFather](https://t.me/BotFather))
- Claude Code CLI authenticated (`claude auth login`)
- A proxy that can reach `api.telegram.org` (if the server has no direct access)

## 1. Install Dependencies

```bash
cd /path/to/claude-code-telegram
poetry install
```

## 2. Configure .env

Copy the example and fill in required fields:

```bash
cp .env.example .env   # if example exists, otherwise edit .env directly
```

Required fields:

```env
TELEGRAM_BOT_TOKEN=<from BotFather>
TELEGRAM_BOT_USERNAME=<bot username without @>
APPROVED_DIRECTORY=/path/to/working/directory
ALLOWED_USERS=<your Telegram numeric user ID>
```

### Proxy for Telegram API

If `api.telegram.org` is not directly reachable, configure a SOCKS5 proxy:

```env
TELEGRAM_PROXY_URL=socks5://127.0.0.1:<socks-port>
```

The proxy port comes from your mihomo/clash runtime config (`socks-port` field in runtime.yaml). **Do not set system-level `HTTPS_PROXY`** — that would also affect Claude Code's own API calls.

## 3. Start the Bot

**Always start with `CLAUDECODE` unset.** If you launch from inside a Claude Code session, the child process will be blocked with "nested session" error.

```bash
cd /path/to/claude-code-telegram
nohup env -u CLAUDECODE poetry run claude-telegram-bot >> logs/bot.log 2>&1 &
```

Check it started:

```bash
tail -f logs/bot.log
```

You should see `Application started` and `getUpdates` HTTP requests.

## 4. Verify Bot is Working

Send any message to the bot in Telegram. If it responds, setup is complete.

If you see `Claude process error: nested session`, you forgot `env -u CLAUDECODE`.

If you see `NetworkError: All connection attempts failed`, the proxy is wrong or not running.

## Common Issues

| Symptom | Cause | Fix |
|---|---|---|
| `nested session` error | Started from inside Claude Code session | Use `env -u CLAUDECODE` when starting |
| `Connection refused` on Telegram API | No direct internet access | Set `TELEGRAM_PROXY_URL` in `.env` |
| Wrong proxy port | Subscription update changed mihomo's `socks-port` | Check `socks-port` in runtime.yaml and update `.env` |
| Bot polling but not responding | Process crashed silently | Check log modification time; restart if stale |

## Restart After Subscription/Proxy Change

If you update your proxy subscription, mihomo's ports may change. After restarting mihomo:

1. Check new socks port: `grep socks-port /path/to/runtime.yaml`
2. Update `TELEGRAM_PROXY_URL` in `.env`
3. Restart the bot with `env -u CLAUDECODE`

## Log Location

Logs are in `logs/` directory. The filename is set at startup time. Use `ls -lt logs/` to find the latest.
