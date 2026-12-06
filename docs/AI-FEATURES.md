# AI Features

This document describes the AI-related capabilities recorded for E-Manager AI.

## Text-based AI assistance

E-Manager AI provides AI-powered conversation functionality through Telegram.

## Voice-message understanding

Introduced in v1.6.0:
- The bot can understand Telegram voice messages.
- Users can interact with the AI by sending voice messages instead of typing.

The public release history does not specify exact language coverage or whether every voice message is transcribed. Those details are intentionally not assumed here.

## Image and PDF analysis

The bot provides supported image and PDF analysis. In v1.4.2, task-status messages were added so users receive feedback while analysis is underway.

Supported formats and file-specific constraints may depend on the current implementation and Telegram limits.

## PDF generation

PDF generation was introduced in v1.4.0 and remains available independently of image generation.

Generated PDFs do not include E-Manager AI branding.

## Image generation status

Image generation was introduced in v1.4.0 with a daily allowance of 4 generations per user. It was temporarily disabled in v1.4.1 due to technical issues.

**Current documented status: temporarily disabled.**

## Responsible use and availability

AI responses and processing depend on external services, API availability, and hosting resources. Feature availability can change between releases.
