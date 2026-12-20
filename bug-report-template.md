# Bug Report Template

Copy this into Jira, GitHub Issues, or wherever you track defects. Keep it short and specific, so a developer can reproduce the problem without asking you anything.

---

**Title**
One line: what is wrong and where. Example: "Checkout accepts a postal code with only letters".

**Severity**
Critical / High / Medium / Low

**Priority**
High / Medium / Low

**Environment**
- Application and version or build:
- URL:
- Browser and version:
- Operating system:
- Test account used:
- Date and time:

**Preconditions**
What state the app must be in before the steps start.

**Steps to reproduce**
1.
2.
3.

**Expected result**
What should have happened, and where that is written down (requirement, user story, design).

**Actual result**
What happened instead. Quote error messages exactly.

**Frequency**
Always / Sometimes (how often) / Once

**Attachments**
Screenshot, screen recording, console log, network request.

**Notes**
Workarounds, related defects, anything you ruled out.

---

## Example

**Title:** Cart badge shows 0 instead of disappearing after removing the last item

**Severity:** Low | **Priority:** Low

**Environment:** Sauce Demo, Chrome, Windows, standard_user

**Steps to reproduce**
1. Log in as standard_user
2. Add one product to the cart
3. Remove it from the products page

**Expected result:** The badge disappears when the cart is empty.

**Actual result:** (Fill this in with what you really see. This example only shows the format.)
