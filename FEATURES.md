# E-Manager AI — Features

E-Manager AI is a Python-based Telegram bot combining AI assistance with personal utilities and Telegram group-management tools.

> **Latest documented version:** v1.9.0  
> **Development status:** Stopped / on hold  
> **Telegram:** [@suprr_manager_bot](https://t.me/suprr_manager_bot)

## AI assistance

- AI-powered text conversations.
- Voice-message understanding in private chats, introduced in v1.6.0.
- Voice-message understanding in group chats, added in v1.9.0.
- Video-file understanding, added in v1.8.0: the bot analyzes a video, understands its context, and summarizes its contents.
- Supported image, PDF, and file analysis.
- YouTube video summarization.
- Improved handling of long messages.
- Task-status messages during supported processing tasks.

The public release history does not specify exact language coverage, transcription behavior, video formats, or video duration limits. Those details are not assumed here.

## File handling

- Supports Telegram file uploads up to **20 MB**, subject to Telegram and runtime constraints.
- PDF generation is available.
- Generated PDFs do not include E-Manager AI branding.

## Image generation

- Introduced in v1.4.0 with a historical daily allowance of 4 generations per user.
- **Currently disabled temporarily** due to technical issues.
- This feature should not be considered available until it is re-enabled.

## Group tools

- Group chat summaries through `/summary`, covering approximately 100–200 recent messages in around 4–5 bullet points.
- Voice-message understanding in group chats.
- Group-management commands for administrators.
- Abusive-word filtering.
- Warning review requests so users can ask an admin to review a warning they believe was issued incorrectly.
- Separate command menus for administrators and regular members.
- A shorter, refined group `/help` message.

## Commands and interface

- Redesigned, simple `/start` welcome message in v1.9.0.
- Refined group `/help` message.
- Fixed private-chat `/help` command information.
- Improved command menu and missing-command fixes in v1.7.0.

## Reminders

- Scheduled reminders are preserved across bot restarts and updates.
- Pending reminders are delivered at their scheduled time while the bot is running.

## Performance

- Concurrent request handling was introduced in v1.3.0.
- The project history documents capacity of up to 64 simultaneous requests. Actual throughput depends on hosting resources, external services, and current load.

## Feature requests

Users can request unsupported features. After confirmation, the request can be forwarded to the owner with request details, relevant conversation context, and available Telegram profile information.

## Availability and development status

Image generation is temporarily disabled; PDF generation remains available. E-Manager AI development is currently stopped / on hold at v1.9.0. This is not a statement that the project has been permanently discontinued.

---

E-Manager AI — One Intelligence. Endless Possibilities.