# Krikbuzz Live

Krikbuzz Live is a demo cricket match centre with a React/Vite frontend and a Node HTTP + WebSocket backend. The match simulator generates persisted demo deliveries; this is not an official cricket data provider.

## Requirements
- Node.js 20+ (recommended)
- npm

## Install and run

```powershell
npm.cmd install
```

Run the backend in Terminal 1:

```powershell
npm.cmd run server
```

Run the frontend in Terminal 2:

```powershell
npm.cmd run dev
```

Open `http://localhost:3000`. The API and WebSocket service runs on `http://localhost:8787`.

## Accounts and admin
- Register a fan account from the Sign in / Join buttons.
- Admin role is assigned only when the registering email matches `ADMIN_EMAIL` at server startup. Set it in your environment before registering the admin account.
- Example PowerShell setup (current terminal only):

```powershell
$env:ADMIN_EMAIL="admin@example.com"
$env:AUTH_SECRET="use-a-long-random-secret"
npm.cmd run server
```

Then register with that email. The admin UI has demo ball and pause/resume controls. Never use the default auth secret for public deployment.

## Implemented backend features
- Local API registration/login with signed expiring bearer tokens
- Persistent JSON demo match, deliveries, predictions and chat
- Demo delivery simulator every 3 seconds while match status is live
- Score calculation from full stored innings; wides/no-balls do not count as legal balls
- WebSocket delivery replay by sequence and live ball/chat/prediction/status events
- One prediction per user per over, server-side lock and over-result points
- Chat size validation, 5-second user rate limit and basic prohibited-phrase moderation
- Server-side admin guard for simulation and match status controls
- Ask Match answers from stored match facts only

## Notes
- The local JSON file is `server/data.json` and is created on first server start.
- This is a challenge/demo implementation. For production use, replace JSON persistence with a transactional database, use a stronger password hashing implementation, add proper moderation/provider integration, configure HTTPS and secrets, and connect an official scoring feed if official live data is required.
