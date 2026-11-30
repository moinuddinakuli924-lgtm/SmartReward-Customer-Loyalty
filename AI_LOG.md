# AI Usage Log

This log records the AI-assisted design and review process. The student should review the code and be prepared to explain it.

## Key prompts / interactions
1. “Design a simple customer loyalty system for a factory selling physical products in boxes.”
2. “List the customer, admin and reward features needed for a mobile-friendly prototype.”
3. “Create a responsive HTML/CSS/JavaScript interface with customer, rewards and admin sections.”
4. “Add product-code validation so a code cannot be claimed twice in the same browser.”
5. “Award 10 points for a valid code and support reward redemption.”
6. “Add an admin dashboard with customer count, claim count and a way to add codes.”
7. “Document assumptions, architecture, data model and a manual test plan.”
8. “Review the prototype for security limitations and explain what would be needed in production.”

## AI mistakes / limitations noticed and corrections
1. **Risk: treating a front-end code check as secure fraud prevention.** A browser-only implementation can be modified and localStorage can be cleared. The project documentation was corrected to state that one-time redemption is only enforced within the same browser and is not production-grade fraud prevention. The production design now requires server-side atomic validation and a database uniqueness constraint.
2. **Risk: presenting a demo PIN as secure admin authentication.** A PIN embedded in JavaScript can be discovered by viewing the source. The UI and README now label `1234` as demo-only and explicitly recommend server-side authentication for production.
3. **Risk: treating an entered product code as independently verified proof of purchase.** The prototype does not connect to factory inventory or receipts. The assumptions and README now explain that codes are illustrative and real codes must be generated and tracked by the factory.

## Human review required
Before submission, run the test plan, confirm the GitHub Pages link works in a private/logged-out browser, and be ready to explain the difference between this prototype and a secure production system.
