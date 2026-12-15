# E-Manager AI — Command Reference

E-Manager AI provides different help information and command menus depending on whether it is used in a private chat or a group. Group administrators receive a separate command set from regular members.

> **Latest documented version:** v1.9.0  
> **Development status:** Stopped / on hold

## Private chat

| Command | Purpose |
|---|---|
| `/start` | Start the bot and display the welcome message. |
| `/help` | Display private-chat help and available personal-chat commands. |
| `/menu` | Open the button menu. |
| `/remind` | Create a reminder. |
| `/reason` | View information about a warning and use the available review workflow. |

You can also interact with the AI using text, supported voice messages, and supported files or media.

## Group chats

| Command / interaction | Purpose |
|---|---|
| `/help` | Display the shorter, group-specific help message. |
| `/rules` | View the group's rules. |
| `/summary` | Summarize recent group discussion into approximately 4–5 bullet points. |
| `/report` | Use the group report workflow. |
| Mention the bot | Address `@suprr_manager_bot` for AI interaction. |
| Reply to the bot | Continue an AI interaction in the group. |

The bot can also understand supported voice messages sent in group chats.

## Group administrator commands

Administrators receive a separate command menu containing the group-management tools available to their role. The exact live command list is controlled by the bot's current configuration and Telegram permissions; consult the administrator's in-chat menu for the authoritative list.

Documented administrator capabilities include:
- Group moderation and member management.
- Warning management.
- Reviewing user requests to appeal warnings.
- Abusive-word filtering and blocked-word management.
- Group protection and management settings.

## Important notes

- Commands shown to a user depend on chat type, role, bot configuration, and Telegram permissions.
- Administrator actions require the bot to have the necessary Telegram rights.
- A user who believes a warning was issued incorrectly can request an admin review.
- This document intentionally avoids listing unverified command names. The live Telegram command menu is the source of truth for the exact administrator command set.
- The bot's username is `@suprr_manager_bot`.

---

See [Features](FEATURES.md) and [Official Release Notes](docs/RELEASE-NOTES.md) for the full documented feature history.