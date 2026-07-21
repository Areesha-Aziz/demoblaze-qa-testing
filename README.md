# Demoblaze QA Testing Project

## Overview

This project documents a complete manual and API testing cycle performed on [Demoblaze](https://www.demoblaze.com), a publicly available e-commerce demo application used for QA practice. The objective was to apply core software quality assurance skills in a real, hands-on environment — from test planning and test case design through defect identification, reporting, and API-level validation.

## Application Under Test

- **Name:** Demoblaze
- **URL:** https://www.demoblaze.com
- **Type:** E-commerce web application (electronics store demo)
- **API Base URL:** https://api.demoblaze.com

## Scope of Testing

The following modules were covered:

| Module | Description |
|---|---|
| Sign Up | New user registration flow |
| Login | User authentication flow |
| Product Browsing | Product listing, category filtering, product detail pages |
| Cart | Add, remove, and review items; total price calculation |
| Checkout | Order placement and confirmation flow |

Out of scope: performance testing, cross-browser testing, and mobile responsiveness (planned for a future iteration).

## Tools Used

| Tool | Purpose |
|---|---|
| Google Sheets | Test case design and execution tracking |
| JIRA | Defect logging and tracking |
| Postman | API request testing and automated assertions |
| Chrome DevTools | API endpoint discovery via Network tab inspection |

## Methodology

1. **Test Planning** — Defined scope, environment, and approach before execution.
2. **Test Case Design** — Wrote 22 manual test cases covering both positive and negative scenarios (valid inputs, boundary values, empty fields, invalid formats) across all five modules.
3. **Test Execution** — Each test case was manually executed against the live application, with actual results recorded against expected results.
4. **Defect Reporting** — Failures and unexpected behavior were logged as formal bug reports in JIRA, including reproduction steps, expected vs. actual results, and priority.
5. **API Testing** — Endpoints were identified through Chrome DevTools network inspection and tested directly in Postman, with automated assertions verifying status codes and response structure.

```

## Results Summary

- **Total test cases executed:** 22
- **Bugs identified:** 3
- **API endpoints tested:** 1+ (product listing endpoint, with additional endpoints discovered via network inspection)

## Key Findings

**1. Checkout form accepts an invalid month value**
The order form allows values outside the valid 1–12 range (e.g., "16") without any client- or server-side validation, and still returns an order confirmation.

**2. Checkout form accepts an incomplete card number**
A card number with fewer digits than a standard card number is accepted without validation, resulting in a confirmed order with an auto-generated date.

**3. No loading indicator during Sign Up / Login**
There is a noticeable delay between submitting login or signup credentials and receiving a response, with no visual feedback (spinner, disabled button, or status message) shown in the interim. This is a usability concern rather than a functional defect — users may assume the request failed and attempt to resubmit.

## What This Project Demonstrates

- Ability to design structured test cases covering both expected and edge-case behavior
- Practical defect reporting using an industry-standard tool (JIRA)
- Understanding of API testing fundamentals, including endpoint discovery and response validation
- Attention to usability issues beyond strict functional pass/fail criteria

## Notes

Demoblaze is a shared public demo environment; some test data (e.g., usernames) may already be in use by other testers and was adjusted accordingly during execution.


Areesha Aziz — Software Quality Assurance (in progress)
www.linkedin.com/in/areesha-aziz-630ab8321
ariisha.aziz@gmail.com
