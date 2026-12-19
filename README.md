# SantaDesk

SantaDesk is a festive Hindi, Hinglish, and English gift helpline concept. Noel guides a caller through recipient, budget, interests, and delivery details, then suggests up to three items from a small illustrative catalogue. It is designed for last-minute gift decisions and for people who prefer a conversation over browsing a gift app.

## Architecture

- `public/`: responsive static UI and local conversation simulator.
- `public/lib/gifts.js`: browser-safe catalogue, deterministic recommendations, budget parsing, and slot extraction; imported by the UI and tests.
- `lib/bolna.js`: Bolna v2 payload, authenticated API client, and phone validation.
- `api/`: Vercel serverless functions for agent provisioning, outbound calls, execution lookup, webhook acknowledgement, and health.
- `test/`: Node built-in tests; no application runtime npm dependencies.

The simulator state exists only in browser memory. It does not call a phone or save data. The webhook acknowledges each event and stores nothing. The catalogue is illustrative; there is no live inventory, checkout, or delivery check.

## Bolna setup

Live status (19 Dec 2026): `BOLNA_API_KEY` is configured on Vercel (Production + Preview), `/api/health` returns `bolnaConfigured:true`, and agent `923df2c8-bf33-4976-8d72-a694f36df682` was created via the app API (Deepgram nova-3 Hindi, Sarvam bulbul:v3 Priya).

Real call proof (19 Dec 2026, 13:04 IST): execution `b94d11c7-367f-417b-bbc6-9ff7cdbcd22c` completed, 172s conversation, Hindi/Hinglish/English transcript captured (recipient Pintu Kumar, age 25, budget ₹500, interests games/office work, 25 Dec delivery; wishlist Regional Recipe Cards ₹499 + Illustrated Desk Calendar ₹399). Total cost 18.0¢ ($0.18; platform 6.0¢, synthesizer 4.464¢, transcriber 2.625¢, LLM 0.367¢), wallet balance after call $4.82. Honest caveats: Bolna `extracted_data`/`summary` returned null for this execution, so structured extraction is not yet proven; the agent also let the caller pick both gifts (₹898 total) above the stated ₹500 budget.

1. Configure `BOLNA_API_KEY` in the server environment. `BOLNA_AGENT_ID` is optional and supplies the default agent for outbound calls.
2. Open the Bolna panel and select **Create Bolna agent**. The server registers a webhook URL from the request host and sends the SantaDesk Noel v2 configuration.
3. Copy the returned `agent_id` into the call form (or set `BOLNA_AGENT_ID` on the server), then enter a destination phone number in E.164 format and a customer display name.
4. Use the returned execution identifier with **Check execution**.

The key is read only by server functions and is never returned to the browser. When it is unset, Bolna endpoints return HTTP 503 with code `BOLNA_KEY_MISSING`; the simulator remains local and usable.

## Run and verify

- `npm test` runs the tests with Node's built-in test runner.
- For local static viewing, serve `public/` with any static file server. Bolna API routes require the Vercel Node runtime; use `vercel dev` with environment variables configured to exercise them locally.
- `npm start` prints the same local development hint.
- Deploy by importing the repository into Vercel and setting the server environment variables. `vercel.json` enables clean URLs.

## API

| Method | Path | Purpose |
| --- | --- | --- |
| POST | `/api/bolna/create-agent` | Create a Bolna agent with a host-derived webhook URL. |
| POST | `/api/bolna/call` | Place an outbound call with `{phone, customerName, agentId?}`. |
| GET | `/api/bolna/execution?id=...` | Fetch an execution by ID. |
| POST | `/api/bolna/webhook` | Validate and acknowledge a Bolna event without persistence. |
| GET | `/api/health` | Return `{ok, bolnaConfigured}` only. |

Copy `.env.example` to `.env.local` for local Vercel development, then fill the server-only values. Never put the Bolna key in frontend code.

## Demo

- Live app: https://santadesk-bolna.vercel.app
- Demo video (90 seconds, narrated with captions): https://santadesk-bolna.vercel.app/demo.mp4
