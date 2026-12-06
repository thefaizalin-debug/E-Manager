# E-Manager AI — Official Release Notes

**Version history:** v1.0.0–v1.7.0  
**Tagline:** One Intelligence. Endless Possibilities.

This document records the released changes in chronological order. Dates are omitted because verified release dates are not available.

## v1.0.0 — Initial Release
- Initial release of E-Manager AI as a Telegram bot.
- AI-powered conversation functionality.
- Welcome experience through `/start`.
- Initial supported file upload limit was 12 MB.
- Group administration tools were present in the early project but were not yet fully operational.

## v1.1.0 — Feature Request System
- Users can request features that are not currently available.
- With user permission, feature requests are forwarded to the bot owner.
- The owner receives the request, relevant conversation context, and available Telegram name and username information.
- User suggestions can help shape future updates.

## v1.1.1 — Welcome Message Improvement
- Redesigned the `/start` welcome message.
- Improved message structure, content arrangement, and presentation.

## v1.1.2 — Minor Fixes & Cleanup
- Removed irrelevant gender-changing commands.
- Removed commands without meaningful functionality.
- Cleaned up the command system.

## v1.1.3 — Reminder Persistence
- Reminders are preserved across bot restarts and updates.
- Previously scheduled reminders remain saved.
- Pending reminders are delivered at their scheduled time, provided the bot is running.

## v1.2.0 — File Upload Limit Upgrade
- Increased the supported file upload limit from 12 MB to 20 MB.
- Enabled users to share larger supported files and documents.

## v1.3.0 — Major Performance Improvement
- Introduced concurrent request processing instead of handling requests one at a time.
- Documented capacity of up to 64 simultaneous user requests.
- Reduced waiting when multiple users send requests around the same time.

## v1.3.1 — Menu & Command Improvements
- Cleaned up command descriptions in the bot menu.
- Added additional owner-related information.
- Improved menu organization and presentation.

## v1.3.2 — Command Response Fix
- Fixed the `/start` command response.
- Fixed the `/help` command response.
- Separated the welcome and help messages.

## v1.4.0 — Image & PDF Generation
- Introduced AI image generation.
- Added a daily allowance of 4 image generations per user.
- Added PDF generation.
- Generated images and PDFs do not include E-Manager AI branding.

## v1.4.1 — Image Generation Update
- Temporarily disabled image generation due to technical issues.
- PDF generation remains available independently.
- Image generation may return after the issues are resolved.

## v1.4.2 — Task Status & Processing Update
- Added processing notifications before supported tasks begin.
- Added status messages while image analysis is in progress.
- Added status messages while PDF analysis is in progress.
- Improved communication while requests are being processed.

## v1.5.0 — Group Chat Summary
- Introduced the `/summary` command for supported groups.
- Summarizes approximately 100–200 recent group messages into around 4–5 bullet points.
- Highlights discussed topics, important discussions, and the overall conversation.

## v1.5.1 — Bug Fix Update
- Fixed a bug related to generating group chat summaries.
- Improved the reliability of the `/summary` command.

## v1.6.0 — Voice Message Support
- Added voice-message understanding.
- Users can interact with the AI using voice messages instead of typing.
- Exact language coverage and transcription behavior are not specified in the public release record.

## v1.7.0 — Group Management Update

### What's New
- Added new commands for managing Telegram groups.
- Added an abusive-word filtering system.
- Users can request an admin review if they believe they received a warning incorrectly.

### What's Improved
- Refined the bot's command menu.
- Fixed missing group-management commands.
- Added separate command menus for admins and regular users.
- Improved the overall group-management experience.

---

**Current documented version:** v1.7.0  
**Note:** Image generation is currently temporarily disabled. PDF generation remains available.
