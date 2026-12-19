# DESIGN — SantaDesk

## Architecture

`public/` serves the responsive UI and browser-safe shared ESM modules from `public/lib/`. Vercel Node functions import the same modules. `lib/bolna.js` handles authenticated Bolna requests server-side. Browser simulator state remains transient; webhook events are acknowledged without storage. `test/` uses Node's built-in test runner.

## Data Model

- Gift: stable ID, name, INR price, relation tags, age-group tags, interest tags, and fit description.
- Simulator slots: recipient relation, age group, INR budget, interests, delivery city/date, chosen gift, and conversation step.
- Wishlist entry: selected catalogue gift and current recipient context, held only in simulator memory.
- Bolna execution: agent ID, execution ID, phone destination, customer display name, status/result from upstream.

## API Contracts

- `POST /api/bolna/create-agent`: no body; derives `https://<request-host>/api/bolna/webhook`; returns Bolna result or `{error,code}`.
- `POST /api/bolna/call`: `{agentId?, phone, customerName}`; uses body agent ID or `BOLNA_AGENT_ID`; forwards the phone as `recipient_phone_number` and customer name as `user_data.customer_name`.
- `GET /api/bolna/execution?id=<id>`: returns Bolna execution result or `{error,code}`.
- `POST /api/bolna/webhook`: JSON event; returns `{received:true,status}` and stores nothing.
- `GET /api/health`: `{ok:true,bolnaConfigured:boolean}`.

## Key Decisions

- ESM throughout — meets the requested module format and supports browser imports without bundling.
- `public/lib/` is the browser-safe source of shared gift logic — static hosting cannot import a module outside `public/`; server code imports that same source.
- Catalogue-derived deterministic scoring — recommendations stay testable and cannot invent gift prices.
- Local simulator is explicitly separate from Bolna — the chat demo must not imply it called a phone.
- Server-only key and typed errors — API credentials remain private and missing configuration is actionable.

## Risks

1. Bolna schemas and provider options can change — verify the request shape against current Bolna API documentation and keep payload shape tests.
2. Browser speech recognition varies by browser — feature-detect and keep text entry fully functional.
3. Simple slot extraction is heuristic — label live fields as extracted guesses and allow continued input to update them.
