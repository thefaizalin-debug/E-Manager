# Reminder System

E-Manager AI includes a reminder feature with persistence across bot restarts.

## Persistence

The v1.1.3 update fixed reminder persistence:
- Previously scheduled reminders remain saved after a bot restart.
- Reminders remain preserved across updates.
- Pending reminders are delivered at their scheduled time, provided the bot is running.

## Availability note

Reminder delivery depends on the bot process being online at the scheduled time. Persistence means reminders are retained; it does not mean the bot can deliver messages while its hosting environment is stopped.

## Troubleshooting

If a reminder is not delivered:
1. Confirm the bot was running around the scheduled time.
2. Check whether the reminder was successfully created.
3. Check the bot's current status and any relevant error logs.

Do not share private logs containing tokens, API keys, or user data in public issues.
