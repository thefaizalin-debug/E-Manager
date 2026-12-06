# E-Manager AI

### One Intelligence. Endless Possibilities.

An intelligent, multifunctional Telegram assistant that brings AI-powered conversations, file understanding, voice-message assistance, reminders, and group-management tools together in one place.

<p align="center">
  <a href="https://t.me/suprr_manager_bot">Open E-Manager AI on Telegram</a>
</p>

---

## Overview

**E-Manager AI** is a Python-based Telegram bot built to make everyday tasks easier through intelligent assistance and practical Telegram tools.

The project is actively developed, with features and improvements introduced through versioned updates. This repository contains public project information and documentation; the bot's private source code and operational credentials are not distributed here.

| Project detail | Information |
|---|---|
| Project | E-Manager AI |
| Platform | Telegram |
| Language | Python |
| Current version | **v1.7.0** |
| Hosting | Local |
| Development status | Active |
| Bot username | [@suprr_manager_bot](https://t.me/suprr_manager_bot) |

## Features

### AI assistant
- AI-powered conversations and assistance.
- Concurrent handling of multiple user requests.
- Understanding of supported voice messages.
- Analysis of supported files, images, and PDFs.
- Task-status updates during supported processing tasks.

### File processing and PDFs
- Upload and analyze supported files through Telegram.
- Supports file uploads up to **20 MB**.
- PDF generation is available.
- Generated PDFs do not include E-Manager AI branding.

### Reminder system
- Scheduled reminders persist across bot restarts.
- Pending reminders are delivered at their scheduled time while the bot is running.

### Group tools
- `/summary` summarizes approximately 100–200 recent group messages into around 4–5 bullet points.
- Group-management commands and moderation tools.
- Abusive-word filtering.
- Warning review requests and separate command menus for admins and regular members.

### Feature requests
- Users can suggest features that are not currently supported.
- The bot asks for confirmation before forwarding a request.
- The owner can receive request details, relevant conversation context, and available Telegram profile information.

### Image generation
- Introduced in v1.4.0 with a historical daily limit of four images per user.
- **Currently temporarily disabled.**
- PDF generation remains available independently.

## Commands

| Command | Description |
|---|---|
| `/start` | Start the bot and view the welcome message |
| `/help` | View help information |
| `/summary` | Summarize recent group conversations |

Command availability may depend on chat type and user permissions. Additional group-management commands are listed in the live Telegram command menu.

## Performance

Concurrent request handling was introduced in v1.3.0. The project history documents capacity of up to **64 simultaneous user requests**.

This is a documented implementation capacity, not a guarantee of uninterrupted service or response time. Actual performance depends on hosting resources, external services, and current load.

## Documentation

### Main guides
- [Feature catalogue](FEATURES.md) — overview of bot capabilities and availability.
- [Command reference](COMMANDS.md) — confirmed commands and command visibility notes.
- [Official release notes](docs/RELEASE-NOTES.md) — human-readable release history from v1.0.0 to v1.7.0.
- [Changelog](CHANGELOG.md) — concise version-by-version changes.
- [Roadmap](ROADMAP.md) — how future work and suggestions are handled.

### Detailed documentation
- [About E-Manager AI](docs/ABOUT.md)
- [AI features](docs/AI-FEATURES.md)
- [Group management](docs/GROUP-MANAGEMENT.md)
- [Reminder system](docs/REMINDERS.md)
- [Feature request system](docs/FEATURE-REQUESTS.md)
- [Release archive](docs/releases/README.md)

### Project policies
- [Support](SUPPORT.md)
- [Contributing to documentation](CONTRIBUTING.md)
- [Security policy](SECURITY.md)

## Development

E-Manager AI is under active development. Features may be improved, temporarily unavailable, or changed as the project evolves.

The current public documentation describes the bot's known capabilities. For the latest availability, try the bot directly on Telegram.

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
