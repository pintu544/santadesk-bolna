# GRILL — SantaDesk

## Q1 — Completion evidence

**Answer:** Run `npm test`, start the app locally, complete the simulator through three recommendations and wishlist confirmation, and exercise API missing-key behavior in the UI.

## Q2 — Stack and layout

**Answer:** Plain HTML/CSS/JS in `public/`, ESM, Vercel functions in `api/`, shared browser-safe modules in `public/lib/` re-exported/imported by server modules, Node tests in `test/`. No application dependencies.

## Q3 — Data and migration

**Answer:** A static 12+ item catalogue in the shared module. Simulator state exists only in browser memory; the webhook validates and acknowledges events without persistence.

## Q4 — Ports and infra

**Answer:** Local Node static/API development without adding dependencies; Vercel deployment compatibility. `BOLNA_API_KEY` is server-only and optional; `BOLNA_AGENT_ID` is optional. No deployment in this task.

## Q5 — The happy path

**Answer:** A caller selects or types answers about recipient, budget, interests, and delivery; the simulator updates extracted fields, recommends three matching gifts, and confirms one in a wishlist. The Bolna panel separately provisions an agent or places and checks a real call when configured.

## Q6 — Boundary cases

**Answer:** Handle Hindi/English budget forms (`2000`, `2k`, `₹1,500`, `do hazaar`), missing or mixed slots, empty catalogue matches, unsupported speech recognition, malformed JSON, invalid E.164, missing agent ID/key, unsupported HTTP methods, and absent execution IDs.

## Q7 — Failure modes

**Answer:** APIs return JSON `{error, code}` with suitable status; missing Bolna credentials produce 503 and `BOLNA_KEY_MISSING`; upstream errors are shown without exposing credentials; microphone and speech synthesis report graceful browser capability states.

## Q8 — Out of scope

**Answer:** Checkout, inventory feeds, delivery guarantees, persistent wishlist or webhook storage, authentication, inbound telephony, and deployment.

## Q9 — Build constraints

**Answer:** No real people's names, emails, or phone numbers in project files. Fictional agent persona and synthetic fixture values are permitted; examples avoid personal contacts.

## Q10 — Review and release

**Answer:** This build creates local files and runs tests/rendered checks only; no git commit, external Bolna mutation, or deploy is part of verification.
