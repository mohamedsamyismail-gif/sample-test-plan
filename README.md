# Sample Test Plan

A test plan, a set of test cases and a bug report template for [Sauce Demo](https://www.saucedemo.com), a free shop built for people to practise testing on.

I put this together to show how I structure test documentation: scope first, then approach, test data, risks, and cases that are easy for someone else to run.

## What's in here

| File | What it is |
|---|---|
| `test-plan.md` | Scope, approach, data, environment, entry and exit criteria, risks |
| `test-cases.csv` | 20 test cases for login, logout, products, cart and checkout (open it in Excel or Google Sheets) |
| `bug-report-template.md` | A template for defect reports, with a short example |

## How the cases are organised

- **High priority:** the core flow plus the most important errors (valid login, locked user, add to cart, complete an order)
- **Medium:** validation messages, sorting, cart behaviour
- **Low:** cosmetic and convenience checks

The cases mix happy paths, negative paths and a few edge cases, such as using the browser Back button after logout.

## Status

The cases are written but not yet executed against the site. Expected results come from how a typical shop should behave. When you run a case and see something different, log it with the bug template.
