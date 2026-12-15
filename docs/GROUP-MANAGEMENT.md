# Group Management

E-Manager AI includes tools intended to help Telegram group administrators manage their communities.

## Documented capabilities

- Group-management commands for administrators.
- A separate command set/menu for administrators and regular members.
- A dedicated, shorter group `/help` message, refined in v1.9.0.
- Voice-message understanding in group chats, added in v1.9.0.
- Group chat summaries through `/summary`.
- Abusive-word filtering to help maintain a cleaner group environment.
- A warning review workflow: users who believe a warning was issued incorrectly can request an admin review.
- Improvements to the command menu and fixes for missing group-management commands in v1.7.0.

## Permissions and command visibility

Administrator actions depend on Telegram group permissions and the bot's configuration. Admin and regular-member command menus are separated, so users may not see identical command lists.

The exact administrator command names should be checked in the live Telegram menu. This document does not invent or assume command names that are not confirmed in the public release history.

## Warning review

A user who believes a warning was issued incorrectly can request that an administrator review it. The review is intended to let admins consider the context and decide whether the warning was appropriate.

## Moderation note

Filtering and warning tools support group administration; they do not replace human moderator judgment. Admins should review disputed warnings fairly and apply group rules consistently.

## Current project status

The latest documented version is **v1.9.0**. Development is currently stopped / on hold.