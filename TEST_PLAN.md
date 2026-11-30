# Manual Test Plan

Run tests in one browser because the prototype uses browser-local storage. Start with a fresh browser profile or clear site data if you need to repeat the seeded-code tests.

| ID | Test | Steps | Expected result |
|---|---|---|---|
| T1 | Home navigation | Open site and tap Customer | Customer section appears |
| T2 | Required fields | Submit empty customer form | Validation message appears; no points awarded |
| T3 | Valid code | Enter name, valid email and `BOX1001` | Success message; balance increases by 10 |
| T4 | Reuse prevention | Submit `BOX1001` again | Invalid/already redeemed message; no extra points |
| T5 | Invalid code | Enter `NOTACODE` | Invalid-code message; no points |
| T6 | Reward insufficient | With fewer than 100 points, redeem coupon | Not-enough-points message |
| T7 | Reward success | Claim enough codes, then redeem a reward | Points decrease by reward cost |
| T8 | Admin login | Enter wrong PIN | Access denied message |
| T9 | Admin login success | Enter `1234` | Dashboard appears |
| T10 | Add code | Add `BOX1006`, then claim it | Code is accepted once and adds 10 points |
| T11 | Admin records | Refresh dashboard after a claim | Customer and claim records update |
| T12 | Mobile layout | Open on a narrow phone screen | Navigation and cards fit the screen |

## Results
Record actual results after running each test:
- Passed: ______
- Failed: ______
- Browser/device: ______
- Date: ______

Do not mark tests as passed until they have actually been run.
