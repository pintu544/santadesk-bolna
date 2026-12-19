# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Stack

Plain HTML, CSS, and JavaScript with ESM; Node.js serverless functions for Vercel; no application npm dependencies. Chosen directly in the brief.

## Users

People facing last-minute Christmas or New Year gift decisions, including callers who prefer Hindi, Hinglish, or English and people who find gift apps difficult to use.

## Product Purpose

SantaDesk helps callers find suitable festive gifts within a stated INR budget through a short, multilingual conversation. Success is a small set of catalogue-backed recommendations and a confirmed wishlist entry.

## Positioning

Gift discovery starts with a conversational Hindi, Hinglish, or English helpline instead of requiring callers to browse a gift app.

## Operating Context

Callers describe who the gift is for, their budget, interests, delivery city, and desired date. A local simulator demonstrates the flow; configured Bolna credentials enable real agent provisioning, outbound calls, and execution lookup.

## Capabilities and Constraints

- The simulator is local and does not place calls or persist data.
- Real voice calls use Bolna only when `BOLNA_API_KEY` is configured; `BOLNA_AGENT_ID` may provide the call agent ID.
- The catalogue and deterministic recommendation logic are the source of gift names and prices.
- The app must work without external fonts, CDNs, or npm runtime dependencies.
- The interface must support keyboard input, responsive layouts, browser speech synthesis, and graceful speech-recognition fallback.
- Inferred from the explicit brief: no checkout or live inventory is expected; catalogue recommendations are illustrative and local.

## Brand Commitments

The name SantaDesk, warm festive voice, deep green/cream/red/gold palette, and no emoji icons are fixed by the brief.

## Evidence on Hand

No existing product assets or customer evidence were supplied. Do not invent testimonials, merchants, delivery guarantees, or live stock claims.

## Product Principles

- Make gift discovery usable as a conversation.
- Keep recommendations within the caller's stated budget.
- Show why each recommendation fits.
- Make the boundary between local simulation and real calls explicit.

## Accessibility & Inclusion

Support Hindi, Hinglish, and English; provide labeled keyboard-usable controls and a graceful message when microphone recognition is unavailable.
