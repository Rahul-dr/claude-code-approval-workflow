# Deployment

Fill this in before the first release, not on the day. Keep secrets and private server details out of it.

## Overview
[What runs where, who uses it, and who owns it]

## Release steps
[Steps in order, who does each one, and the safe time to release]

## Before
- [ ] Tests passed
- [ ] Backup taken, and restore steps known
- [ ] Database changes timed on realistic data
- [ ] Tokens and certificates are not close to expiry
- [ ] No unexpected edits on the server
- [ ] Users warned about anything they will notice

## After
- [ ] The app itself responds, not only a green pipeline
- [ ] Database changes finished
- [ ] Sign-in works
- [ ] The new feature works
- [ ] Logs are clean and scheduled jobs run

Never restart the app while a database change is still running.

## Undo
[When to go back, the exact steps and order, and what cannot be undone]

## Settings
| Setting name | Used by | Restart or rebuild? |
|---|---|---|

## Expiry dates
| Item | Expires | Reminder | Owner |
|---|---|---|---|

## Problems and fixes
| Date | Problem | Cause | Fix |
|---|---|---|---|
