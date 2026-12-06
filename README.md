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
- Handles requests from multiple users concurrently.
- Supports analysis of supported files and documents.
- Provides task-status updates for supported processing tasks.

### File processing and PDFs
- Upload and analyze supported files through Telegram.
- Supports file uploads up to **20 MB**.
- PDF generation is available.
- Generated PDFs do not include E-Manager AI branding.

### Voice-message understanding
- Understands supported Telegram voice messages and uses their content to provide relevant assistance.

### Reminder system
- Create reminders through Telegram.
- Reminder data persists across bot restarts.
- Pending reminders are delivered at their scheduled time while the bot is running.

### Group conversation summaries
- Use `/summary` in supported groups to summarize recent discussions.
- Summarizes approximately 100–200 recent group messages.
- Produces a concise summary of approximately 4–5 bullet points.

### Group administration and moderation
- Group moderation and member-management tools.
- Warning management, including review and appeal workflow.
- Abusive-word filtering.
- Additional moderation improvements are introduced through ongoing development.

### Welcome and help experience
- Welcome message for users starting the bot.
- Separate `/start` and `/help` experiences.
- Telegram command menu improvements.

### Feature request workflow
- Users can suggest features that are not currently supported.
- The bot asks for confirmation before forwarding a request.
- The owner receives request details, relevant conversation context, and available Telegram user information.

### Image generation
- Introduced in v1.4.0 with a daily limit of four images per user.
- **Currently temporarily disabled.**
- PDF generation remains available independently.

## Commands

| Command | Description |
|---|---|
| `/start` | Start the bot and view the welcome message |
| `/help` | View help information |
| `/summary` | Summarize recent group conversations |

Command availability may depend on the chat type and the user's permissions.

## Performance

The bot's concurrent request handling was improved in v1.3.0 and is documented as supporting up to **64 simultaneous user requests**.

This is a documented implementation capacity, not a guarantee of uninterrupted service or response time. Actual performance can depend on hosting resources and external service limits.

## Documentation

- [Changelog](CHANGELOG.md) — release history and recorded changes.
- [Release notes PDF](docs/Release%20Notes%20%26%20Changelog.pdf) — previously published release documentation.

## Development

E-Manager AI is under active development. Features may be improved, temporarily unavailable, or changed as the project evolves.

The current public documentation describes the bot's known capabilities. For the latest availability, try the bot directly on Telegram.

## Privacy and repository scope

This repository is intended for public-facing project documentation. The bot's private source code is not being published.

Never commit bot tokens, API keys, private configuration, database files, or user data to this repository.

## Try E-Manager AI

**[Open @suprr_manager_bot on Telegram](https://t.me/suprr_manager_bot)**

---

<p align="center">

**E-Manager AI**  
*One Intelligence. Endless Possibilities.*

</p>
