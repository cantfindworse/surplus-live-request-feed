# Surplus live request feed

A single static page that shows a sample of real requests settled on the Surplus Intelligence marketplace, using its public market API (`/api/markets`, `/api/markets/feed`).

The API releases a sample every 15 minutes, a few minutes after it settles. The page checks every 3 seconds and replays each sample line by line. Older lines load as you scroll down.

The "Intelligence vs price" link in the menu (or `index.html#chart`) switches to a live chart of intelligence against price: each model's best price on offer on Surplus right now, weighted by Surplus's measured token mix, against its Artificial Analysis Intelligence Index, which the page reads from OpenRouter's public model list (`https://openrouter.ai/api/v1/models`). Prices are rechecked every minute while the chart is open. Models with no score are left out.

`migration.html` is the SURPLUS V1 to V2 migration tracker in the same plain style. It reads the Base blockchain through public RPC endpoints and Surplus's public migration config, and loads deposit history from `history.json`, which the scheduled GitHub Action (`update-history.mjs`, every 30 minutes) keeps up to date; anything newer is read from the chain. It is read-only and never asks for a wallet.

`playground.html` is a small playground: paste a Surplus API key, pick a model from Surplus's model list and prompt it, with the reply streamed in and its tokens and cost shown. Image models return a picture instead. The key is kept for the browser tab only and is sent only to `api.surplusintelligence.ai`.

Everything runs in the visitor's browser; there is no server. Open `index.html` from any static host.
