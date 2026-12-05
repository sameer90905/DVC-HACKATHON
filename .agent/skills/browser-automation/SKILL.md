---
name: browser-automation
description: "Validate real browser behavior and user journeys using available browser automation tools."
---

# Browser Automation

## Mission
Test the application as a user would, using the available browser automation capability.

## Use this skill when
Checking rendered UI, forms, navigation, responsive behavior, authentication flows, or end-to-end scenarios.

## Workflow
1. Confirm the app is running at the correct local or authorized test URL.
2. Identify the user journey and expected result before interacting.
3. Test the flow with realistic inputs, including invalid and boundary inputs.
4. Inspect console errors, failed network requests, and visible error states when tooling allows.
5. Check keyboard navigation, focus behavior, labels, and responsive layouts.
6. Capture concise evidence for failures, such as screenshots, logs, and reproduction steps.
7. Re-test after fixes.
8. Clean up test data when safe and appropriate.

## Engineering rules
- Use only authorized environments and accounts.
- Do not submit real payments, send real messages, or perform irreversible actions unless explicitly authorized.
- Never expose credentials in screenshots or logs.
- Avoid brittle selectors when accessible roles or stable test IDs are available.
- Do not claim browser verification if no browser interaction occurred.

## Deliverables
List tested journeys, viewport/browser context where known, observed failures, evidence, and verification status.
