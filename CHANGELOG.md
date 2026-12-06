# E-Manager AI — Changelog

All notable releases, features, improvements, and fixes for E-Manager AI are documented here.

The newest release appears first. Release dates are omitted where they have not been verified.

## [v1.7.0] — Group Management Update

### Added
- Added new commands for managing Telegram groups.
- Added an abusive-word filtering system to help maintain a cleaner group environment.
- Added a workflow for users to request an admin review if they believe they received a warning incorrectly.

### Improved
- Refined the bot's command menu.
- Fixed missing group-management commands.
- Added separate command menus for admins and regular users.
- Improved the overall group-management experience.

## [v1.6.0] — Voice Message Support

### Added
- Added voice-message understanding.
- Users can interact with the AI using voice messages instead of typing.

## [v1.5.1] — Group Summary Bug Fix

### Fixed
- Fixed a bug related to generating group chat summaries with `/summary`.
- Improved the reliability of the `/summary` command.

## [v1.5.0] — Group Chat Summary

### Added
- Introduced the `/summary` command for supported group chats.
- Summarizes approximately 100–200 recent group messages.
- Produces concise summaries in approximately 4–5 bullet points.
- Highlights discussed topics, important discussions, and the overall conversation.

## [v1.4.2] — Task Status & Processing Updates

### Improved
- Added task-status messages before supported image and PDF analysis tasks.
- Added status messages while image analysis is in progress.
- Added status messages while PDF analysis is in progress.
- Improved communication while tasks are being processed.

## [v1.4.1] — Image Generation Temporarily Disabled

### Changed
- Temporarily disabled image generation due to technical issues.
- PDF generation remains available independently.

## [v1.4.0] — Image & PDF Generation

### Added
- Introduced AI image generation.
- Set a daily limit of 4 image generations per user.
- Added PDF generation.
- Generated images and PDFs do not include E-Manager AI branding.

## [v1.3.2] — Command Response Improvements

### Fixed / Improved
- Fixed the `/start` command response.
- Fixed the `/help` command response.
- Separated the welcome message from help information.

## [v1.3.1] — Menu & Command Improvements

### Improved
- Cleaned up Telegram command descriptions.
- Added additional owner-related information.
- Improved command-menu organization.

## [v1.3.0] — Concurrent Request Processing

### Added / Improved
- Introduced concurrent request handling.
- Documented capacity of up to 64 simultaneous user requests.
- Reduced the one-at-a-time request bottleneck.

## [v1.2.0] — File Upload Limit Upgrade

### Improved
- Increased the supported Telegram file upload limit from 12 MB to 20 MB.

## [v1.1.3] — Reminder Persistence

### Fixed
- Fixed reminder persistence across bot restarts.
- Previously scheduled reminders remain saved after restarts and updates.
- Pending reminders are delivered at their scheduled time while the bot is running.

## [v1.1.2] — Command Cleanup

### Changed
- Removed irrelevant gender-changing commands.
- Removed commands without meaningful functionality.
- Cleaned up the command system.

## [v1.1.1] — Welcome Message Redesign

### Improved
- Redesigned the `/start` welcome message.
- Improved message structure and presentation.

## [v1.1.0] — Feature Request System

### Added
- Added a workflow for users to request unsupported features.
- Requests are forwarded to the owner only after user confirmation.
- The owner receives request details, relevant prior conversation context, and available Telegram user information.

## [v1.0.0] — Initial Release

### Introduced
- Initial release of E-Manager AI on Telegram.
- AI-powered conversation functionality.
- Welcome experience through the `/start` command.
- Initial file upload support with a 12 MB limit.
- Initial group administration tools were part of the project but were not yet fully operational.

---

*Release dates are not listed because verified dates are not available in the release history.*

**E-Manager AI — One Intelligence. Endless Possibilities.**
