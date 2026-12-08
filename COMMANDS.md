# E-Manager AI — Command Reference

This guide lists the commands and command behaviours currently documented for E-Manager AI. Telegram may display different commands depending on the chat type, the user's role, and the bot's configuration.

## Personal chat

| Command | Purpose |
|---|---|
| `/start` | Start the bot and open its welcome experience. |
| `/menu` | Open the button menu containing available PDFs and links. |
| `/remind` | Create a reminder, using a time such as `30m` or `10:00 AM`. |
| `/reason <code>` | View the reason associated with a warning and submit an appeal if the warning seems incorrect. |

You can also use the bot without a command for AI conversations, supported image/question analysis, PDF and ZIP/file analysis, link or YouTube summaries, and voice-message understanding.

## Group commands and interaction

| Command / interaction | Purpose |
|---|---|
| `/rules` | View the group's rules. |
| `/summary` | Summarize recent group messages into approximately 4–5 points. Reply to a message to request a summary focused on that message/context. |
| `/report` | Report a member's message. Use it as a reply to the message being reported. |
| Mention the bot | Mention `@suprr_manager_bot` to address the AI in a group. |
| Reply to the bot | Reply to a bot message to continue the AI interaction. |

## Group administrator commands

These commands are intended for group administrators:

| Command | Purpose |
|---|---|
| `/ban` | Ban a member from the group. |
| `/kick` | Remove a member from the group. |
| `/mute` | Restrict a member from sending messages. |
| `/unmute` | Remove a member's mute restriction. |
| `/warn` | Issue a warning to a member. |
| `/unwarn` | Remove a warning from a member. |
| `/warns` | View a member's warnings. |
| `/lock` | Lock group messaging. |
| `/unlock` | Unlock group messaging. |
| `/addword` | Add a word to the group's blocked-word list. |
| `/delword` | Remove a word from the blocked-word list. |
| `/badwords` | View the blocked-word list. |

**Warning threshold:** Three strikes trigger an automatic 24-hour mute, as described for the moderation system.

## Owner-only commands

| Command | Purpose |
|---|---|
| `/broadcast` | Send a message to the bot's users. |

The owner can also review reports and moderation/action logs.

## Automatic group protections

Depending on the group's configuration, the bot can apply:
- Welcome messages for new members.
- Automatic deletion of spam links.
- Anti-flood protection.
- Blocked-word filtering.
- An administrator whitelist.

## Availability notes

- Administrator commands require the bot to have the necessary Telegram administrator rights and the user to have the required role.
- Owner-only functions are restricted to the bot owner.
- Some commands may be hidden from users who are not eligible to use them.
- Telegram's command menu can vary by chat scope and permissions. If a command is not visible, check the bot's current in-chat menu and configuration.
- The bot's username is `@suprr_manager_bot`.