# 🛠 Setup and Deployment

## 📋 Prerequisites

Before setting up the bot, make sure you have the following:

- Python 3.8 or newer
- Git, to clone the project
- A Telegram bot token, obtained by messaging [@BotFather](https://t.me/BotFather) on Telegram

## ⚙️ Installation

**1. Clone the repository**

```bash
git clone https://github.com/sirchidiya-svg/telegram-authkeys-bot.git
cd telegram-authkeys-bot
```

**2. Install dependencies**

```bash
python -m pip install -r requirements.txt
```

## 🔑 Environment variables

<p align="justify">
Create a file named .env in the project root. Two variables are required and the bot will refuse to start without either of them.
</p>

```ini
TELEGRAM_TOKEN=your_bot_token_here
ENCRYPTION_KEY=your_fernet_key_here
```

<p align="justify">
ENCRYPTION_KEY has to be a valid Fernet key, since every saved key and detail is encrypted with it before being written to the database. Generate one with this one line command and paste the result into your .env file.
</p>

```bash
python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"
```

<p align="justify">
A few more variables are optional and only needed for specific setups.
</p>

| Variable | Default | Purpose |
|---|---|---|
| `WEBHOOK_URL` | not set | If set, the bot runs in webhook mode instead of polling |
| `WEBHOOK_PATH` | `webhook` | Path segment appended to `WEBHOOK_URL` |
| `PORT` | `8443` | Port the bot listens on in webhook mode |
| `SUBSCRIPTION_PRICE_STARS` | `100` | Price of the thirty day subscription in Telegram Stars |
| `PRIVACY_POLICY_URL` | this repo's GitHub Pages link | URL shown on the privacy policy button |

## ▶️ Running the bot

```bash
python app.py
```

<p align="justify">
On first launch, the bot creates authkeys.db automatically in the project folder to handle persistent storage. This file is listed in .gitignore so it never gets committed.
</p>

## ☁️ Deployment

<p align="justify">
The repository includes a Procfile, so it can be deployed as is to a platform such as Railway or Heroku. Set the same environment variables through your host's dashboard rather than a local .env file, and set WEBHOOK_URL if you want the host to use webhook mode instead of polling.
</p>