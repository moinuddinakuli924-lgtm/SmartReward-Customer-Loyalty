# SmartReward – Customer Loyalty Rewards System

## Overview
SmartReward is a browser-based academic demonstration of a factory customer loyalty programme. Customers enter a one-time product code from a purchased box, earn 10 points, view their balance and redeem rewards. A demo admin dashboard shows customers, claims and outstanding points, and can add product codes.

## Features
- Customer name/email entry and product-code validation
- One-time code redemption within the same browser
- 10 points per accepted product code
- Reward redemption: 100-point coupon, 150-point free delivery, 200-point gift
- Demo admin dashboard (PIN `1234`) with customer and claim summaries
- Add new product codes
- Responsive layout for mobile and desktop

## Technology
HTML5, CSS3, vanilla JavaScript and browser `localStorage`. No build tools or dependencies are required.

## Run
1. Open `index.html` in a modern browser, or enable GitHub Pages for the repository.
2. Go to Customer and use a sample code: `BOX1001` to `BOX1005`.
3. Each sample code can be claimed once in that browser.
4. Open Admin and enter demo PIN `1234`.

## GitHub Pages deployment
Repository → Settings → Pages → Deploy from a branch → `main` → `/(root)` → Save. Wait for the published URL shown on the Pages screen.

## Important limitations
This is a front-end prototype. Browser storage is not shared between devices and can be edited or cleared by a user. The demo PIN is visible in the source code. Therefore this prototype does **not** provide production-grade fraud prevention, identity verification, secure administration, or a central customer database. A real deployment must use a server-side API, authenticated admin accounts, a database, cryptographically random single-use codes, rate limiting, audit logs and atomic code redemption.

## Project files
- `index.html` – application structure
- `style.css` – responsive styling
- `app.js` – demo business logic
- `ASSUMPTIONS.md` – documented assumptions
- `ARCHITECTURE.md` – stack, data model and flow
- `AI_LOG.md` – AI interaction and review log
- `TEST_PLAN.md` – manual test cases and expected results
- `.env.example` – placeholders for a future backend
