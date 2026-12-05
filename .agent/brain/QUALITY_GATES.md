# Quality Gates

A release is not considered demo-ready until the applicable gates pass.

## Product
- [ ] The core problem is clearly stated.
- [ ] The main user journey works end to end.
- [ ] Every visible primary action works.
- [ ] No critical placeholder or fake functionality remains.

## Engineering
- [ ] Application starts reliably.
- [ ] Production build succeeds.
- [ ] Typecheck/lint/tests pass where configured.
- [ ] API input and output are validated.
- [ ] Errors and loading states are handled.
- [ ] Secrets are stored outside source control.

## UX
- [ ] Layout works at target screen sizes.
- [ ] Main action is obvious.
- [ ] Empty, loading, success, and failure states are understandable.
- [ ] Text and controls are readable and accessible.

## Deployment
- [ ] BREEZEDEPLOY deployment succeeds.
- [ ] Live URL works in a fresh session.
- [ ] Production environment variables are configured.
- [ ] Critical API and database connections work.

## Submission and pitch
- [ ] GitHub source is pushed.
- [ ] Organizer access is granted as instructed.
- [ ] Demo is rehearsed.
- [ ] Claims match implemented and verified functionality.
