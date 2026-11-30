# Assumptions

The assignment leaves implementation details open. This prototype uses the following documented assumptions:

1. **One code per box:** Each physical product box contains one unique code.
2. **Points value:** Every successfully claimed product code awards 10 points.
3. **Customer identifier:** Email address is used as the demo customer key because it is familiar and easy to enter.
4. **No payment integration:** The product code is treated as evidence of purchase for this classroom prototype; no receipt or payment gateway is connected.
5. **Sample codes:** `BOX1001`–`BOX1005` are seeded for demonstration and are not real production codes.
6. **Rewards:** A 100-point discount coupon, 150-point free delivery and 200-point gift are illustrative rewards.
7. **Admin access:** PIN `1234` is a demonstration-only shortcut, not secure authentication.
8. **Storage:** Browser localStorage is used to keep the demo self-contained and dependency-free. Data is local to one browser/device.
9. **Code reuse:** A code is removed from the available-code list after a successful claim in the same browser.
10. **Scope:** The deliverable is a front-end proof of concept. A production system requires a backend, database and server-side validation.

These choices keep the prototype usable on a phone and straightforward to demonstrate, while the security limitations are explicitly disclosed.
