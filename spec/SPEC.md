# SPEC — SantaDesk

## Problem

People facing last-minute Christmas or New Year gifting often do not know what suits the recipient within budget. Gift apps can also be difficult for elderly callers and people who prefer Hindi or Hinglish. SantaDesk provides a simple multilingual voice-style conversation and catalogue-backed shortlist.

## Users

- Gift buyers seeking quick, budget-aware festive recommendations.
- Callers who prefer Hindi/Hinglish/English conversation to browsing an app.

## Functional Requirements

- FR-1: The system SHALL clearly distinguish its local simulator from real Bolna calls and state whether an API key is configured.
- FR-2: The simulator SHALL accept typed or quick-reply input for recipient, budget, interests, delivery city/date, update structured slots, recommend up to three catalogue items with INR price and fit reasons, and capture a wishlist selection.
- FR-3: The simulator SHALL offer optional browser speech synthesis and feature-detected microphone recognition with a graceful fallback.
- FR-4: The catalogue SHALL contain at least 12 festive gifts with prices and relation/age/interest tags and support a budget filter.
- FR-5: Shared deterministic logic SHALL parse common numeric and Hindi budget phrases, extract basic slots, and score gifts reproducibly.
- FR-6: The Bolna panel SHALL display the configured agent summary and expose agent creation, outbound call, and execution lookup with visible success/error states.
- FR-7: The APIs SHALL validate methods and inputs, protect the API key, return JSON errors, and report missing keys with HTTP 503 and code `BOLNA_KEY_MISSING`.
- FR-8: The webhook SHALL validate JSON, persist nothing, and acknowledge received status while logging only status and execution ID.
- FR-9: The health endpoint SHALL report only `ok` and whether Bolna is configured.
- FR-10: The app SHALL provide accessible labels, keyboard operation, responsive styling, an offline-safe system font stack, and no real-person details.
- FR-11: The repository SHALL include a README, environment example, Vercel config, ignore rules, and Node built-in tests for the specified logic and Bolna configuration.

## Non-Functional Requirements

- NFR-1: Static assets and simulator logic SHALL require no external network, font, CDN, or application npm dependency.
- NFR-2: The browser SHALL never receive or store `BOLNA_API_KEY`; server responses and logs SHALL not expose it.
- NFR-3: Simulator state and webhook events SHALL remain in memory/request scope and not be stored persistently.

## Out of Scope

- Payment, checkout, live inventory, shipping estimates/guarantees, persistent customer data, authentication, inbound calling, and deployment.
- Production verification against a configured Bolna account or telephone provider.
