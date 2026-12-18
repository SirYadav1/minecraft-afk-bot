# Minecraft AFK Bot

Multi-account Minecraft bot with Telegram control, a web dashboard, and automatic reconnects.

## What it does

- Runs several bot accounts at once from `accounts.json`, each with its own state
- Connects with mineflayer, watches for chat prompts, and sends `/login <password>` when asked
- Keeps bots active with small head rotations and periodic random movements
- Reconnects automatically after kicks and timeouts
- Lets admins control bots and read status from Telegram
- Serves a web dashboard for bot status, logs, and account management
- Includes a separate PM2 controller for start, stop, and restart, plus an HTTP/WS file editor interface
- Provides staff login, punishment logging, and a staff dashboard

## Requirements

- Node.js 16 or newer (18+ recommended)
- A Minecraft Java server that allows offline/cracked logins
- A Telegram bot token and admin chat ID

## Install

```bash
git clone https://github.com/SirYadav1/minecraft-afk-bot.git
cd minecraft-afk-bot
npm install
```

## Configure

Copy the environment template and set your Telegram token:

```bash
cp .env.example .env
```

Edit `.env` with your values:

```env
TELEGRAM_BOT_TOKEN=123456:ABC-DEF...
```

Add your accounts to `accounts.json`:

```json
{
  "accounts": [
    {
      "username": "bot_username",
      "password": "your_password",
      "status": "active"
    }
  ]
}
```

`accounts.json`, `.env`, `config.json`, `staff_passwords.json`, `whitelist.txt`, and `logs/` are gitignored. Keep them out of commits.

Before starting, open `index.js` and update the hardcoded values near the top:

| Setting | Current value |
| --- | --- |
| `serverIp` | `insanesmp.net` |
| `serverPort` | `25565` |
| `dashboardPort` | `20056` |
| `START_COOLDOWN` | `45000` ms |
| `TELEGRAM_CHAT_ID` | hardcoded chat ID |
| `ADMIN_IDS` | hardcoded Telegram admin IDs |

`DASHBOARD_PASSWORD` currently falls back to `staff123`. Change it before exposing the dashboard. Staff passwords are read from `staff_passwords.json` when present.

## Run

```bash
npm start
```

For process management:

```bash
pm2 start ecosystem.config.js
pm2 logs
```

`ecosystem.config.js` starts two processes: `bot-controller` from `pm2-controller.js` and `minecraft-afk-bot` from `index.js`. The controller listens on WebSocket port `3001`.

## Telegram commands

Only the Telegram IDs in `ADMIN_IDS` can use these commands.

| Command | Description |
| --- | --- |
| `/status` | Show bot status, health, food, and uptime |
| `/on <username\|all>` | Start one bot or all bots |
| `/off <username>` | Stop one bot |
| `/restart <username\|all>` | Restart one bot or all bots |
| `/send <username> <message>` | Send a chat message through one bot |
| `/all <command>` | Send a command through every online bot |
| `/punish <playername>` | Run a staff check through the primary bot |
| `/ping` | Check server status |
| `/reload` | Reload accounts from `accounts.json` |
| `/offd` | Disable the dashboard |
| `/ond` | Enable the dashboard |
| `/<username> <command>` | Send a command through a specific bot |

## Dashboard

Open the dashboard in a browser:

```text
http://localhost:20056
```

Available pages: `index.html`, `bot-panel.html`, `bot-editor.html`, and `staff_dashboard.html`. Dashboard access uses a password and the Telegram admin checks. Keep it behind a firewall or reverse proxy if it is reachable from the internet.

## Project structure

```text
minecraft-afk-bot/
├── index.js                 main bot, Telegram handler, and dashboard server
├── pm2-controller.js        PM2 start/stop/restart controller over WebSocket
├── ecosystem.config.js      PM2 process definitions
├── accounts.json            bot accounts (gitignored)
├── .env                     Telegram token (gitignored)
├── .env.example             environment template
├── index.html               main dashboard
├── bot-panel.html           bot control panel
├── bot-editor.html          HTTP/WS file editor interface
├── staff_dashboard.html     staff dashboard
├── logs/                    runtime logs (gitignored)
└── README.md
```

## Notes

- The server address, ports, chat ID, and admin IDs are constants in `index.js`, not environment variables.
- The bot sends the account password in chat when it detects a login prompt. Only use accounts you are authorized to operate.
- Do not commit credentials, account files, or logs.

## License

MIT. See [LICENSE](LICENSE).
