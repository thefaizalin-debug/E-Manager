# E-Manager AI — Features

E-Manager AI is a Python-based Telegram bot designed to combine AI assistance with useful group and everyday utilities.

> **Current documented version:** v1.7.0  
> **Telegram:** [@suprr_manager_bot](https://t.me/suprr_manager_bot)

## AI assistance

- AI-powered text conversations.
- Voice-message understanding, introduced in v1.6.0. Exact language coverage and transcription behavior are not specified in this public feature record.
- Supported image and PDF analysis, with task-status messages while analysis is in progress.

## File handling

- Supports Telegram file uploads up to **20 MB**, subject to Telegram and runtime constraints.
- PDF generation is available.
- Generated PDFs do not include E-Manager AI branding.

## Image generation

- Introduced in v1.4.0 with a historical daily allowance of 4 generations per user.
- **Currently disabled temporarily** due to technical issues.
- This feature should not be considered available until it is re-enabled in a future update.

## Group tools

- Group chat summaries through `/summary`, covering approximately 100–200 recent messages in around 4–5 bullet points.
- Group-management commands for administrators.
- Abusive-word filtering.
- Warning review requests so users can ask an admin to review a warning they believe was issued incorrectly.
- Separate command menus for administrators and regular members.

## Reminders

- Scheduled reminders are preserved across bot restarts and updates.
- Pending reminders are delivered at their scheduled time while the bot is running.

## Performance

- Concurrent request handling was introduced in v1.3.0.
- The project history documents capacity of up to 64 simultaneous requests. Actual throughput depends on hosting resources, external services, and current load; this is not a guaranteed service-level commitment.

## Feature requests

Users can request unsupported features. After the user confirms, the request can be forwarded to the owner with the request details, relevant conversation context, and available Telegram profile information.

## Availability notes

Features can change between releases. Image generation is currently disabled; PDF generation remains available. For the latest command availability, check the bot's Telegram command menu and `COMMANDS.md`.

---
E-Manager AI — One Intelligence. Endless Possibilities.
