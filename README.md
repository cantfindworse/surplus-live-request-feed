# Surplus live request feed

A single static page that shows a sample of real requests settled on the Surplus Intelligence marketplace, using its public market API (`/api/markets`, `/api/markets/feed`).

The API releases a sample every 15 minutes, a few minutes after it settles. The page checks every 3 seconds and replays each sample line by line. Older lines load as you scroll down.

The "Intelligence vs price" link in the menu (or `index.html#chart`) switches to a live chart of intelligence against price: each model's best price on offer on Surplus right now, weighted by Surplus's measured token mix, against its Artificial Analysis Intelligence Index, which the page reads from OpenRouter's public model list (`https://openrouter.ai/api/v1/models`). Prices are rechecked every minute while the chart is open. Models with no score are left out.

`migration.html` is the SURPLUS V1 to V2 migration tracker in the same plain style. It reads the Base blockchain through public RPC endpoints and Surplus's public migration config, and loads deposit history from `history.json`, which the scheduled GitHub Action (`update-history.mjs`, every 30 minutes) keeps up to date; anything newer is read from the chain. It is read-only and never asks for a wallet.

## Playground

`playground.html` lets anyone try a model on Surplus with their own API key: paste the key, pick a model, type a prompt. `playground-docs.html` is its user guide, linked from the playground only.

- **Every kind of model, one box.** The model list comes from Surplus (`/v1/models`), busiest in the last 24 hours first, and the page picks the right call for each kind: text streams from `/chat/completions`, images come from `/images/generations`, speech from `/audio/speech`, and music and video run as jobs on `/music/generations` and `/video/generations` that the page polls until the file is ready.
- **Pictures and speech from text models.** A text model that supports tools is offered two: `generate_image` and `speak`. When it uses one, the page makes the picture or speech with a cheap image or speech model and shows it in the same reply.
- **Costs shown.** Each reply shows its tokens, cost and time; the credit balance updates after each paid request. Music and video show Surplus's estimate and maximum before the file arrives.
- **No data retention.** There is no server and no database. The key, prompts and replies go directly from the browser to `api.surplusintelligence.ai`. The key is held in `sessionStorage` for the open tab only; the conversation lives in page memory. Only the theme and the last model picked are kept in `localStorage`. No analytics, cookies or third-party scripts.
- **Locked down.** A Content-Security-Policy allows connections to Surplus's API only, so the key cannot be sent anywhere else. Finished music and video are played from Surplus's short-lived storage links, which the policy permits for media players only.

Not covered: models that need a file to start from (image editing, image-to-video, speech-to-text) and embeddings. What Surplus and its sellers keep of a request is governed by Surplus, not by this page.

Everything runs in the visitor's browser; there is no server. Open `index.html` from any static host.
