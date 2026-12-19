# TASKS — SantaDesk

## Slice 1 — Catalogue and simulator

- [x] T-1: Add shared catalogue, recommendation scoring, budget parsing, and slot extraction. Done means deterministic results, reasons, and requested Hindi/English examples have tests. Unblocks: T-2.
- [x] T-2: Build responsive simulator, live slot panel, speech controls, catalogue and budget filter. Done means the full conversation and wishlist path works with keyboard and graceful speech fallback. Unblocks: T-3.

## Slice 2 — Bolna integration

- [x] T-3: Add payload builder, fetch helper, E.164 validator, and Bolna unit coverage. Done means payload contract and missing-key error are tested. Unblocks: T-4.
- [x] T-4: Add serverless API handlers and Bolna UI forms. Done means method/input validation, honest missing-key behavior, and result/error rendering are wired. Unblocks: T-5.

## Slice 3 — Ship-ready project and verification

- [x] T-5: Add health and no-storage webhook handlers, README, environment sample, ignore rules, and Vercel config. Done means configuration and endpoints are documented and files contain no secrets or real personal contacts. Unblocks: T-6.
- [x] T-6: Run `npm test`, start locally, inspect desktop/mobile render and exercise main simulator/API error states. Done means tests pass and actual rendered UI is reviewed. Unblocks: complete.
