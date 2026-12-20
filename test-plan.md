# Test Plan: Sauce Demo online shop

Sauce Demo (https://www.saucedemo.com) is a free practice shop built for testers. This plan shows how I'd structure testing for a small e-commerce flow: login, browse, cart, checkout.

| | |
|---|---|
| Document owner | Mohamed Samy |
| Application | Sauce Demo web shop |
| Version | 1.0 |

## 1. Purpose

Confirm that a customer can log in, pick products, manage a cart and complete an order, and that errors are shown clearly when something goes wrong.

## 2. Scope

**In scope**
- Login and logout
- Product list and sorting
- Cart: add, remove, badge count
- Checkout: customer details, order overview, order completion
- Error messages on the screens above

**Out of scope**
- Performance and load testing
- Security testing beyond basic session behaviour
- Real payments (the site does not take any)
- Mobile apps

## 3. Test approach

| Level | How |
|---|---|
| Functional | Manual execution of the cases in `test-cases.csv` |
| Negative | Invalid input, empty fields, locked account |
| Regression | Re-run the High priority cases after every build |
| Exploratory | Time-boxed sessions (30 min) on the checkout flow |

Test design techniques: equivalence partitioning and boundary checks for form fields, plus a simple state-transition view of the cart (empty, has items, checked out).

## 4. Test data

The site publishes its own demo accounts on the login page.

| User | Purpose |
|---|---|
| standard_user | Normal happy-path user |
| locked_out_user | Should be blocked at login |
| problem_user | Known to show UI problems, useful for exploratory work |

All demo accounts use the password shown on the login page.

## 5. Environment

- Browsers: latest Chrome and Firefox
- Desktop, 1920x1080 and a narrow window (about 600 px wide) for a basic responsive check

## 6. Entry and exit criteria

**Entry**
- Build is deployed and the site loads
- Test cases are reviewed
- Demo accounts work

**Exit**
- All High priority cases executed
- No open Critical or High defects
- Medium defects triaged and accepted or scheduled

## 7. Defect handling

- Defects are logged with the template in `bug-report-template.md`
- Severity: Critical (blocks the flow), High (major feature broken), Medium (workaround exists), Low (cosmetic)
- Each defect is retested after the fix, and related High cases are re-run

## 8. Risks

| Risk | What I'd do |
|---|---|
| The site is a shared demo and behaves differently at times | Record the date and browser with every result |
| Little documentation of expected behaviour | Note my assumptions in each case and flag them for confirmation |
| Test accounts can be changed by other users | Re-check account behaviour at the start of each session |

## 9. Deliverables

- This test plan
- Test cases (`test-cases.csv`)
- Defect reports
- A short execution summary after each cycle
