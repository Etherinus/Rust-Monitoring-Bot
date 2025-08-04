<div align="center">
  <h1>Rust Monitoring Bot</h1>
  <p>Live player count and status tracking for your Rust server in Discord</p>
  <p>
    <img src="https://img.shields.io/badge/Node.js-18%2B-339933?style=for-the-badge&logo=node.js&logoColor=white" alt="Node 18+">
    <img src="https://img.shields.io/github/stars/Etherinus/Rust-Monitoring-Bot?style=for-the-badge" alt="GitHub stars">
    <img src="https://img.shields.io/badge/License-MIT-FFB000?style=for-the-badge" alt="MIT License">
  </p>
</div>

---

## 🔥 Features

* **Live player count** - fetches numbers from BattleMetrics and shows them in bot presence
* **Status embeds** - optional periodic messages with online, queue and wipe info
* **One command setup** - `/set-server <BattleMetrics-ID>` and you are done
* **Configurable interval** - choose how often updates run (1-60 min)
* **No database** - everything via environment variables

---

## 📸 Screenshots

<p align="center">
  <img src="https://i.imgur.com/oIQrhRU.png" alt="Informational Embeds" width="460"><br>
  <img src="https://i.imgur.com/nZiIsSB.png" alt="Multiple Servers Monitoring" width="460">
  <img src="https://i.imgur.com/9C4B9My.png" alt="Single Server Monitoring" width="460">
</p>

---

## ⚙️ Requirements

| component       | version                             |
| --------------- | ----------------------------------- |
| Node.js         | 18+                                 |
| Discord.js      | v14                                 |
| Gateway Intents | Guilds GuildMessages MessageContent |
| BattleMetrics   | public API (no key needed)          |

---

## 🚀 Quick start

```bash
git clone https://github.com/Etherinus/Rust-Monitoring-Bot.git
cd Rust-Monitoring-Bot
npm install
```

### Environment variables

Create a `.env` file in the project root:

```dotenv
TOKEN=YOUR_DISCORD_BOT_TOKEN
CLIENT_ID=YOUR_APP_ID
GUILD_ID=TEST_GUILD_ID          # remove for global commands
SERVER_ID=123456                # BattleMetrics server ID
INTERVAL=5m                     # 1m-60m
CHANNEL_ID=000000000000000000   # optional - embed output channel
```

* `TOKEN` - bot token from Discord Developer Portal
* `SERVER_ID` - numeric ID of your Rust server on BattleMetrics
* `INTERVAL` - polling interval (default 5 m)
* `CHANNEL_ID` - if set, status embeds are sent there - otherwise only presence updates

### Register slash commands

```bash
npm run register
```

### Run

```bash
npm start # production
npm run dev # development with auto restart
```

---

## 🛠️ How it works

1. Bot logs in using `TOKEN`.
2. Every `INTERVAL` it requests `https://api.battlemetrics.com/servers/<SERVER_ID>`.
3. It builds a string `[players/max - queued]` (queue part omitted if zero).
4. Updates presence with ActivityType **Watching** and optionally sends an embed.

---

## 🧰 Tech stack

<p align="center">
  <img src="https://img.shields.io/badge/Node.js-18%2B-339933?style=for-the-badge&logo=node.js&logoColor=white" alt="Node.js">
  <img src="https://img.shields.io/badge/Discord.js-v14-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord.js">
  <img src="https://img.shields.io/badge/BattleMetrics-API-FF5500?style=for-the-badge" alt="BattleMetrics API">
</p>

---

## 🙌 Support

Open an Issue or contact the author on Discord: **etherinus**

---

## 📄 License

MIT – see `LICENSE`
