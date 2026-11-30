# Architecture

## Stack and rationale
- **HTML5:** semantic page structure and forms.
- **CSS3:** responsive layout for phone and desktop.
- **Vanilla JavaScript:** simple client-side interactions without installation or build tooling.
- **localStorage:** temporary browser-local persistence for an easy classroom demo.

This stack was selected because the project must be easy to run from a static GitHub Pages site and accessible from a mobile browser. It is not a recommended production architecture for loyalty points.

## Data model (prototype)

**Customer**
- `email` (demo key)
- `name`
- `points` (integer balance)

**ProductCode**
- `code` (unique string)
- available codes are stored in a browser-local list; claimed codes are removed from it

**Claim**
- `email`
- `code`
- `date`

## User flow
```mermaid
flowchart TD
 A[Customer buys boxed product] --> B[Finds unique code inside box]
 B --> C[Enters name, email and code]
 C --> D{Code available in this browser?}
 D -- No --> E[Show invalid or already redeemed]
 D -- Yes --> F[Add 10 points to customer balance]
 F --> G[Record claim and remove code]
 G --> H[Customer redeems eligible reward]
```

## Admin flow
```mermaid
flowchart TD
 A[Admin opens dashboard] --> B[Enters demo PIN 1234]
 B --> C[View customers, claims and points]
 C --> D[Add a new product code]
```

## Production design recommendations
A production implementation should replace localStorage with a server API and relational database. The server must generate high-entropy codes, store only secure code hashes where appropriate, enforce a unique constraint on claimed codes, and perform claim plus point-credit in one database transaction. Admin access should use proper authentication and role-based authorization. Add rate limiting, audit logging, monitoring, backups and HTTPS. The browser must never be trusted to decide point balances.
