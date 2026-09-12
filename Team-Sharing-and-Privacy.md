# 🎮 Commands

<p align="justify">
This page lists every command AuthKeys Bot responds to, grouped by what each one does.
</p>

## Getting started

| Command | Syntax | Description |
|---|---|---|
| `/start` | `/start` | Shows a welcome message with a short summary and buttons for the full command list and the privacy policy |
| `/help` | `/help` | Sends a contact link for support, collaboration or sponsorship |

## Generating keys

| Command | Syntax | Description |
|---|---|---|
| `/numeric` | `/numeric` | Generates a random 8 digit numeric key, with a Regenerate button on the reply |
| `/alphanumeric` | `/alphanumeric` | Generates a random 8 character key guaranteed to contain at least one letter and one digit, with a Regenerate button on the reply |

## Saving and finding keys

| Command | Syntax | Description |
|---|---|---|
| `/save` | `/save {title} {details}` | Must be sent as a reply to a key message the bot generated. Extracts that key and stores it, encrypted, with your title and details |
| `/find` | `/find {title}` | Retrieves the stored key, details and timestamp for a title. In a group with team sharing on, also finds teammates' entries and shows who saved them |

## Deleting and exporting

| Command | Syntax | Description |
|---|---|---|
| `/delete` | `/delete {title}` | Deletes one of your own saved entries by title |
| `/delete_all_my_data` | `/delete_all_my_data` | Deletes all of your own saved entries, after a Yes or Cancel confirmation |
| `/export_my_data` | `/export_my_data` | Exports saved data for the current chat only. In a DM, your own entries there. In a group with sharing off, your own entries there. In a group with sharing on, every teammate's entries there, labeled with who saved each one |

## Team sharing

| Command | Syntax | Description |
|---|---|---|
| `/team_sharing` | `/team_sharing on` or `/team_sharing off` | Toggles shared visibility for the group it is run in. Running it with no argument shows the current status. Group chats only |

## Credits and subscription

| Command | Syntax | Description |
|---|---|---|
| `/status` | `/status` | Shows trial days left and credits remaining today, or your subscription expiry date |
| `/subscribe` | `/subscribe` | Sends a Telegram Stars invoice for thirty days of unlimited credits |

## 💡 Step-by-step example

1. User sends `/alphanumeric`
2. Bot replies `🔑 Alphanumeric Key: A7K9P2WX`
3. User replies directly to that message with `/save myserver production environment key`
4. User can later retrieve it at any time by sending `/find myserver`

## Guest mode

<p align="justify">
Guest mode is not a command but a reply to being mentioned. If someone writes an at mention of the bot in a group the bot has not joined, and includes the word numeric or alphanumeric in the same message, the bot answers with a key of that type. Guest replies are capped at five per user per day, separately from the main credit plan.
</p>