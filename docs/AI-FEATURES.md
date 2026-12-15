# AI Features

This document describes the AI-related capabilities recorded for E-Manager AI through v1.9.0.

## Text-based AI assistance

E-Manager AI provides AI-powered conversation functionality through Telegram. The v1.9.0 update improved handling of long messages.

## Voice-message understanding

Introduced in v1.6.0:
- The bot can understand Telegram voice messages in private chats.

Extended in v1.9.0:
- The bot can also understand voice messages sent in group chats.

The public release history does not specify exact language coverage or whether every voice message is transcribed. Those details are intentionally not assumed here.

## Video-file understanding

Introduced in v1.8.0:
- The bot can analyze an uploaded video file.
- It can understand the video's context.
- It can summarize the video's contents.

Specific supported formats, duration limits, and file-size constraints are not specified in the public release record.

## Image and PDF analysis

The bot provides supported image and PDF analysis. In v1.4.2, task-status messages were added so users receive feedback while supported analysis tasks are underway.

## YouTube video summarization

The bot supports YouTube video summarization. A bug affecting this feature was fixed in v1.9.0.

## PDF generation

PDF generation was introduced in v1.4.0 and remains available independently of image generation. Generated PDFs do not include E-Manager AI branding.

## Image generation status

Image generation was introduced in v1.4.0 with a daily allowance of 4 generations per user. It was temporarily disabled in v1.4.1 due to technical issues.

**Current documented status: temporarily disabled.**

## Availability

AI responses and processing depend on external services, API availability, and hosting resources. Development is currently stopped / on hold at v1.9.0.