# E-Manager AI — Official Release Notes

**Version history:** v1.0.0–v1.9.0  
**Latest version:** v1.9.0  
**Development status:** Stopped / on hold  
**Tagline:** One Intelligence. Endless Possibilities.

This document records the released changes in chronological order. Dates are omitted because verified release dates are not available.

## v1.0.0 — Initial Release
- Initial release of E-Manager AI on Telegram.
- Introduced AI-powered conversation functionality and the initial welcome experience.
- Initial file upload support with a 12 MB limit.
- Initial group administration tools were present but not yet fully operational.

## v1.1.0 — Feature Request System
- Users can request features that are not currently available.
- With user confirmation, feature requests are forwarded to the bot owner.
- The owner receives the request, relevant conversation context, and available Telegram name and username information.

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

## v1.3.0 — Concurrent Request Processing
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
- Introduced AI image generation with a daily allowance of 4 image generations per user.
- Added PDF generation.
- Generated images and PDFs do not include E-Manager AI branding.

## v1.4.1 — Image Generation Update
- Temporarily disabled image generation due to technical issues.
- PDF generation remains available independently.
- Image generation may return after the issues are resolved.

## v1.4.2 — Task Status & Processing Update
- Added processing notifications before supported tasks begin.
- Added status messages while supported image and PDF analysis tasks are in progress.
- Improved communication while requests are being processed.

## v1.5.0 — Group Chat Summary
- Introduced the `/summary` command for supported groups.
- Summarizes approximately 100–200 recent group messages into around 4–5 bullet points.
- Helps members catch up on recent group discussions.

## v1.5.1 — Group Summary Bug Fix
- Fixed a bug related to generating group chat summaries.
- Improved the reliability of the `/summary` command.

## v1.6.0 — Voice Message Support
- Added voice-message understanding in private chats.
- Users can interact with the AI using voice messages instead of typing.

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

## v1.8.0 — Video Understanding
- Added video-file understanding.
- The bot can analyze a video, understand its context, and summarize its contents.

## v1.9.0 — Group Voice & Refinement Update

### What's New
- Extended voice-message understanding to group chats.

### What's Improved
- Redesigned the group `/help` message with a shorter, clearer, more polished layout.
- Redesigned the `/start` welcome message with a simple, polished layout.
- Fixed the private-chat `/help` command information.

### Bug Fixes
- Fixed an issue affecting long messages.
- Fixed the YouTube video summarizer bug.

---

## Current project status

**Latest version:** v1.9.0  
**Development:** Stopped / on hold.

Development is currently paused at v1.9.0. This does not mean the project has been permanently discontinued. No further release is planned unless development resumes.

**Availability note:** Image generation is temporarily disabled. PDF generation remains available independently.

**E-Manager AI — One Intelligence. Endless Possibilities.**