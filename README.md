# E-Manager AI

### One Intelligence. Endless Possibilities.

An intelligent, multifunctional Telegram assistant combining AI conversations, file and media understanding, reminders, and group-management tools.

<p align="center">
  <a href="https://t.me/suprr_manager_bot">Open E-Manager AI on Telegram</a>
</p>

---

## Project overview

**E-Manager AI** is a Python-based Telegram bot designed to make everyday tasks easier through AI assistance and practical Telegram tools.

This repository contains public-facing project information and documentation only. The bot's private source code, credentials, and deployment configuration are not published here.

| Project detail | Information |
|---|---|
| Project | E-Manager AI |
| Platform | Telegram |
| Language | Python |
| Latest version | **v1.9.0** |
| Development status | **Stopped / on hold** |
| Hosting | Local |
| Bot username | [@suprr_manager_bot](https://t.me/suprr_manager_bot) |

Development is currently on hold. This does not mean the project has been permanently discontinued. No further release is planned unless development resumes.

## Features

### AI assistant and media understanding
- AI-powered text conversations.
- Voice-message understanding in private chats and group chats.
- Video-file understanding: analyzes a video, understands its context, and summarizes its content.
- Supported image, PDF, and file analysis.
- YouTube video summarization.
- Task-status messages for supported processing tasks.
- Improved handling of long messages.

### File handling
- Supported Telegram file uploads up to **20 MB**, subject to Telegram and runtime constraints.
- PDF generation is available.
- Generated PDFs do not include E-Manager AI branding.

### Reminders
- Scheduled reminders persist across bot restarts.
- Pending reminders are delivered at their scheduled time while the bot is running.

### Group tools
- Group conversation summaries through `/summary`.
- Voice-message understanding in group chats.
- Group-management commands for administrators.
- Abusive-word filtering.
- Warning review requests so users can ask admins to review a warning they believe was issued incorrectly.
- Separate command menus for administrators and regular members.
- Refined group `/help` guidance.

### Feature requests
- Users can suggest features that are not currently supported.
- The bot asks for confirmation before forwarding a request.
- The owner can receive request details, relevant conversation context, and available Telegram profile information.

### Image generation
- Introduced in v1.4.0 with a historical daily limit of four images per user.
- **Currently temporarily disabled.**
- PDF generation remains available independently.

## Commands

The bot provides separate help and command experiences for private chats and groups. Group administrators receive a separate command set from regular members.

- `/start` — opens the welcome message.
- `/help` — shows help information appropriate to the chat context.
- `/menu` — opens the bot's button menu.
- `/remind` — reminder workflow.
- `/reason` — warning-related reason/review workflow.
- `/rules` — displays group rules.
- `/summary` — summarizes recent group discussion.
- `/report` — report workflow.

For administrator-only commands, consult the live Telegram menu because command visibility depends on the user's role and group configuration. See [Command Reference](COMMANDS.md).

## Performance

Concurrent request handling was introduced in v1.3.0. The project history documents capacity of up to **64 simultaneous user requests**. This is a documented implementation capacity, not a guarantee of uninterrupted service or response time.

## Documentation

- [Feature catalogue](FEATURES.md)
- [Command reference](COMMANDS.md)
- [Official release notes](docs/RELEASE-NOTES.md)
- [Changelog](CHANGELOG.md)
- [Roadmap and development status](ROADMAP.md)
- [About E-Manager AI](docs/ABOUT.md)
- [AI features](docs/AI-FEATURES.md)
- [Group management](docs/GROUP-MANAGEMENT.md)
- [Reminder system](docs/REMINDERS.md)
- [Feature request system](docs/FEATURE-REQUESTS.md)
- [Release archive](docs/releases/README.md)

## Privacy and repository scope

This repository is intended for public-facing project information and documentation. The bot's private source code is not being published.

Never commit bot tokens, API keys, private configuration, database files, chat exports, or user data to this repository.

## Try E-Manager AI

**[Open @suprr_manager_bot on Telegram](https://t.me/suprr_manager_bot)**

---

<p align="center">

**E-Manager AI**  
*One Intelligence. Endless Possibilities.*

</p>