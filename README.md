# Surplus live request feed

A single static page that shows a sample of real requests settled on the Surplus Intelligence marketplace, using its public market API (`/api/markets`, `/api/markets/feed`).

The API releases a sample every 15 minutes, a few minutes after it settles. The page checks every 3 seconds and replays each sample line by line. Older lines load as you scroll down.

The "Intelligence vs price" link in the menu (or `index.html#chart`) switches to a live chart of intelligence against price: each model's best price on offer on Surplus right now, weighted by Surplus's measured token mix, against its Artificial Analysis Intelligence Index, which the page reads from OpenRouter's public model list (`https://openrouter.ai/api/v1/models`). Prices are rechecked every minute while the chart is open. Models with no score are left out.

Everything runs in the visitor's browser; there is no server. Open `index.html` from any static host.
