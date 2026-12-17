# Surplus live request feed

A single static page that shows a sample of real requests settled on the Surplus Intelligence marketplace, using its public market API (`/api/markets`, `/api/markets/feed`).

The API releases a sample every 15 minutes, a few minutes after it settles. The page checks every 3 seconds and replays each sample line by line. Older lines load as you scroll down.

Everything runs in the visitor's browser; there is no server. Open `index.html` from any static host.
