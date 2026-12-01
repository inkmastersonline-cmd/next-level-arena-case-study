# Next Level Gaming & Esports Arena: case study

**A website and a mobile app for an esports venue in Sandton, Johannesburg, sharing one pricing engine.**

[Live site](https://next-level-arena-web.vercel.app) · Source code: private, walkthrough available on request · Built 2026

> Built for the IIE Work Integrated Learning module (XHAW5112), where I was Team Leader of a three-person team. All 88 commits in the codebase are mine.

---

## The problem

The venue sells seven offerings: four packages (from R1 500) and three single-session experiences (from R750). A customer should be able to:

1. browse everything on the web or on their phone,
2. build one quotation that applies the venue's multi-booking discount and shows 15% VAT separately, and
3. send that quotation to staff as a booking request.

The hard requirement: **the website and the app must never disagree about what something costs.**

## My role

- **Team Leader:** split the roles, administered the GitHub repository, ran consistency audits and handled submissions.
- **Engineer:** designed the monorepo and wrote the shared core package, the Next.js website and API, and the Expo mobile app.

## Architecture

```mermaid
flowchart LR
    subgraph packages
        core["@nla/core<br/>catalogue · pricing · Zod validation · API contract"]
        tokens["@nla/tokens<br/>colour · type · spacing · motion"]
    end
    core --> web["apps/web<br/>Next.js 15 + React 19"]
    core --> mobile["apps/mobile<br/>Expo SDK 57 · React Native"]
    tokens --> web
    tokens --> mobile
    mobile -->|quote request| api
    web --> api["API routes<br/>/api/quote-requests · /api/enquiries"]
    api --> db[("Postgres<br/>(PGlite locally)")]
    db --> outbox["Outbox"]
    outbox -->|"/api/cron/deliver"| staff["Staff email"]
```

## Engineering decisions

**One source of truth.** The catalogue, prices, discount rules, validation schemas and API contract live in a single TypeScript package, `@nla/core`. The web app, the mobile app and the server all import it, so a price change happens in exactly one place.

**Money is never a float.** Every amount is an integer number of cents. `0.1 + 0.2 !== 0.3` is not an acceptable failure on a page that quotes people money. VAT and discounts round half away from zero (the convention SARS expects), so a total is never a cent off the sum of the lines the customer saw.

**The discount ladder is data, not if-statements:**

```ts
export const DISCOUNT_TIERS: readonly DiscountTier[] = [
  { minItems: 1, rate: 0 },
  { minItems: 2, rate: 0.05 },
  { minItems: 3, rate: 0.1 },
  { minItems: 4, rate: 0.15 },
];

export function discountRateFor(itemCount: number): number {
  if (!Number.isFinite(itemCount) || itemCount < 1) return 0;
  let rate = 0;
  for (const tier of DISCOUNT_TIERS) {
    if (itemCount >= tier.minItems) rate = tier.rate;
  }
  return rate;
}
```

**A booking request is never lost.** A submitted request is stored first and delivered afterwards through an outbox and a scheduled delivery job. If email is down, the request waits instead of failing. With no configuration at all, the app still runs: it keeps an on-disk database and holds mail in the outbox.

**Two editions, proven to agree.** The site also exists as a hand-written HTML edition, kept as a no-build fallback. A dedicated parity tool tests it against `@nla/core` on every selection, every validation case and every failure message, and fails if they ever disagree.

## Quality

- **35 test files** (Vitest): pricing, selection, validation, API routes, delivery, the SQL layer and the security headers
- Strict TypeScript type-checking across every workspace
- Security headers defined in code and tested

## Stack

| Layer | Tools |
|---|---|
| Shared core | TypeScript, Zod, Vitest |
| Web | Next.js 15, React 19, Radix UI, GSAP, Lenis, Vercel Analytics |
| Mobile | Expo SDK 57, React Native, Expo Router, AsyncStorage |
| Data and delivery | Postgres (postgres.js), PGlite for local development, outbox and cron delivery |
| Design | Figma high-fidelity screens, kept in sync with the code |
| Hosting | Vercel |

## What I learned

- A shared core package removes a whole class of bugs: the two apps cannot drift apart on price.
- Treat money as integers from day one, and decide the rounding rule on purpose.
- Design for failure: an outbox turns "the email server was down" from lost business into a short delay.
- Leading a team means keeping the design, the code and the documents telling the same story.

---

Thabiso Motsitsi · [inkmastersonline@gmail.com](mailto:inkmastersonline@gmail.com) · [GitHub profile](https://github.com/inkmastersonline-cmd)

_Last updated: December 2026_
