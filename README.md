<div align="center">

# 🤖 NR ONE BOT

### A Telegram bot for selling VPN services, with fully automated config creation.

<p>
  <a href="https://t.me/Nr_onev">
    <img src="https://img.shields.io/badge/Telegram-Channel-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram Channel"/>
  </a>
  <a href="https://t.me/NRONESEC">
    <img src="https://img.shields.io/badge/Telegram-Group-229ED9?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram Group"/>
  </a>
  <a href="https://t.me/Nr_onev">
    <img src="https://img.shields.io/badge/Docs-nronebot.com-38BDF8?style=for-the-badge&logo=readthedocs&logoColor=white" alt="Documentation"/>
  </a>
</p>

<p>
  <a href="https://github.com/NR-Vortex/stargazers">
    <img src="https://img.shields.io/github/stars/NR-Vortex/nr-one-bot?style=flat-square&color=f5c518" alt="Stars"/>
  </a>
  <a href="https://github.com/NR-Vortex/network/members">
    <img src="https://img.shields.io/github/forks/NR-Vortex/nr-one-bot?style=flat-square" alt="Forks"/>
  </a>
  <a href="https://github.com/NR-Vortex/issues">
    <img src="https://img.shields.io/github/issues/NR-Vortex/nr-one-bot?style=flat-square" alt="Issues"/>
  </a>
  <a href="https://github.com/NR-Vortex/blob/main/LICENSE">
    <img src="https://img.shields.io/github/license/NR-Vortex/nr-one-bot?style=flat-square" alt="License"/>
  </a>
  <img src="https://img.shields.io/badge/PHP-8.4.27%2B-777BB4?style=flat-square&logo=php&logoColor=white" alt="PHP 8.4.27+"/>
</p>

</div>

---

## 📚 Contents

- [Overview](#-overview)
- [Documentation](#-documentation)
- [Supported Panels](#-supported-panels)
- [Payment Gateways](#-payment-gateways)
- [Features](#️-features)
- [Installation](#-installation)
- [Command Line](#-command-line)
- [Free vs. Pro](#-free-vs-pro)
- [Languages](#-languages)
- [Support the Project](#-support-the-project)
- [Contributors](#-contributors)
- [License](#-license)

---

## ✨ Overview

**NR ONE BOT** sells VPN subscriptions on Telegram and automates the whole flow: purchase, payment, config creation and service management.

It connects to your panels, creates configs automatically, accepts many payment methods, and comes with a **Telegram Mini App** for customers and a **web admin panel** for you.

---

## 📖 Documentation

The full manual and support are available through **[NR TEAM on Telegram](https://t.me/Nr_onev)**.

| Section | What it covers |
|---------|----------------|
| **شروع** (Getting started) | Requirements, server and shared-host install, CLI, updating and removing |
| **ساختار** (Structure) | Repository layout, database tables, which file does what |
| **پنل‌ها** (Panels) | Adding each panel type, protocols and inbounds, manual configs, nodes |
| **فروشگاه** (Shop) | Products, categories, trial accounts, On-Hold, bulk purchase, manual sale, renewals |
| **پرداخت** (Payments) | Card-to-card, online and crypto gateways, wallet and refunds |
| **مدیریت** (Administration) | Admin roles, feature switches, report channel, texts, forced join, web panel |
| **رشد و بازاریابی** (Growth) | Referrals, cashback, discount and gift codes, lottery, reseller system |
| **نگهداری** (Operations) | Cron jobs, backup and restore, security checklist, troubleshooting |

---

## 🧩 Supported Panels

| | |
|---|---|
| Marzban | Pasarguard |
| Marzneshin | 3x-ui (Sanaei) |
| Hiddify | Rebecca |
| Nexora | WGDashboard (WireGuard) |
| WG-Mate | MikroTik |
| IBSng | NR TEAM Agent |
| Manual sale | |

---

## 💳 Payment Gateways

| Gateway | Type |
|---------|------|
| Card-to-card | Manual (receipt + admin approval) |
| Variza | Automated card-to-card |
| AbanGateway | Automated card-to-card |
| Zarinpal | Online gateway |
| Aqayepardakht | Online gateway |
| IranPay | Online gateway |
| NOWPayments | Crypto |
| CubePay | Crypto |
| Offline crypto | Manual (admin approval) |
| Telegram Stars | Telegram |

---

## ⚙️ Features

**Sales**
- Automated config creation for every purchase, with QR codes
- Trial accounts, bulk purchase and On-Hold services
- Renewal, extra volume, extra time and location change

**Customers**
- Telegram Mini App
- Wallet, purchase history and service management
- Support, FAQ and tutorials
- Phone verification and forced channel join

**Growth**
- Referrals, cashback, discount and gift codes
- Lottery and wheel of fortune
- Agent / reseller system with their own bots

**Administration**
- Web admin panel in four languages
- Multiple admins with roles
- Editable bot texts and username formats
- Automatic backups, expiry reminders and reports

---

## 🚀 Installation

### Requirements

| | |
|---|---|
| **Server** | A clean Ubuntu 22.04 / 24.04 / 26.04 or Debian 12 / 13 |
| **Domain** | A domain pointed to the server's IP |
| **Stack** | PHP 8.5.12+ (or 8.4.27+), Apache, MySQL / MariaDB and SSL, installed by the script |

> 💡 Start from a fresh server with no web server, database or panel on it.

### Install, update, remove

Run this as **root**:

```bash
curl -o install.sh -L https://raw.githubusercontent.com/NR-Vortex/nr-one-bot/main/install.sh && bash install.sh
```

### Quick install from GitHub

The same installer can be downloaded and executed in one command:

```bash
sudo -i
curl -fsSL https://raw.githubusercontent.com/NR-Vortex/nr-one-bot/main/install.sh -o /root/install.sh
chmod +x /root/install.sh
/root/install.sh install --channel auto
```

After installation, the server command is `nronebot`:

```bash
nronebot install
nronebot update
nronebot remove
nronebot backup
nronebot import
nronebot update-php
nronebot renew
```

For a non-interactive installation:

```bash
nronebot install --token 'BOT_TOKEN' --admin 'ADMIN_ID' --domain 'bot.example.com' --channel auto
```

After the first install, open the same menu any time with `nronebot`:

```
1) Install          4) Update PHP       7) Migrate Free → Pro
2) Update           5) Renew SSL        8) Help
3) Remove           6) Backup database  9) Import database
                                        0) Exit
```

---

## 💻 Command Line

The menu items can also run directly, which is handy for scripts.

| Command | What it does |
|---------|--------------|
| `nronebot install` | Install the bot |
| `nronebot update` | Update the bot |
| `nronebot remove` | Remove the bot and its services |
| `nronebot update-php` | Upgrade PHP to the required version |
| `nronebot renew` | Renew the SSL certificate |
| `nronebot backup` | Back up the database and send it to Telegram |
| `nronebot import` | Import a database from an SQL file (beta) |
| `nronebot migrate` | Migrate Free → Pro |

| Option | Description |
|--------|-------------|
| `--token` | Telegram bot token |
| `--admin` | Admin chat ID |
| `--domain` | Domain, e.g. `bot.example.com` |
| `--db-user` / `--db-pass` | Database username and password |
| `--version` | A specific release, e.g. `0.9.1` |
| `--channel` | `release`, `beta` or `auto` |
| `-h`, `--help` | Show help |

```bash
nronebot install --token 123:ABC --admin 111 --domain bot.example.com --version 0.9.1
nronebot update --channel release
```

---

## 💎 Free vs. Pro

| | Free | Pro |
|---|:---:|:---:|
| Automated sales and config creation | ✅ | ✅ |
| Trial accounts, wallet and service management | ✅ | ✅ |
| All supported panels and payment gateways | ✅ | ✅ |
| Advanced customization and analytics | — | ✅ |
| Extra management modules | — | ✅ |

📌 **How to buy Pro:** [see on Telegram](https://t.me/nronebotperimium/4)

---

## 🌍 Languages

The bot and the web panel are fully translated into:

🇮🇷 Persian (فارسی) · 🇬🇧 English · 🇷🇺 Russian (Русский) · 🇨🇳 Chinese (中文)

---

## 💵 Support the Project

If NR ONE BOT helps your business, you can support its development with a crypto donation:

<a href="https://nowpayments.io/donation/mahdi">
  <img src="https://img.shields.io/badge/Donate-NowPayments-1A1A2E?style=for-the-badge&logo=bitcoin&logoColor=white" alt="Donate"/>
</a>

---

## 👥 Contributors

<a href="https://github.com/NR-Vortex/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=mahdiMGF2/nronebot" alt="Contributors"/>
</a>

---

## 📄 License

Copyright (C) 2025 [NR ONE BOT](https://github.com/NR-Vortex) and contributors.

NR ONE BOT is released under the [GNU AGPL v3](LICENSE), with the additional terms in [NOTICE](NOTICE):

- Keep the `NOTICE` file and the attribution to **NR ONE BOT** in the web panel footer and the bot's about message.
- Do not present this project, or a renamed copy of it, as your own original work.
- Do not use the NR ONE BOT name to sell copies of this project or services based on it.
- If you run a modified version, mark it as modified and offer its source code to its users.

---

<div align="center">

📖 [Documentation](https://t.me/Nr_onev) · 💬 [Channel](https://t.me/Nr_onev) · 👥 [Group](https://t.me/NRONESEC) · ⭐ [Star on GitHub](https://github.com/NR-Vortex)

</div>
