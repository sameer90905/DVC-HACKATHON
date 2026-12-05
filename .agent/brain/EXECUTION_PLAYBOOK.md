# Hackathon Execution Playbook

## Phase 0 — Before topic announcement
- Confirm Git, Node.js, package manager, editor, browser, and network access.
- Create/verify BREEZEDEPLOY account and email.
- Confirm GitHub authentication and repository push access.
- Prepare a minimal deployable starter only if it does not constrain the eventual solution.
- Do not build a speculative project before the topic is known.

## Phase 1 — Understand the challenge
1. Read the complete brief and rules.
2. Extract deliverables, deadline, constraints, judging criteria, and required technologies.
3. Identify users and the central problem.
4. List assumptions and blockers.
5. Ask only essential clarifying questions.

## Phase 2 — Choose the solution
1. Generate at least three plausible approaches quickly.
2. Compare user value, novelty, feasibility, risk, and demo strength.
3. Select one differentiated direction.
4. Define a narrow MVP and explicit non-goals.
5. Map MVP capabilities to judging criteria.

## Phase 3 — Design and architecture
- Choose the simplest stack that fits the requirements and team capability.
- Define one end-to-end user journey.
- Specify components, API contracts, data model, integrations, and environment variables.
- Agree on file ownership if multiple agents/developers work in parallel.
- Avoid unnecessary microservices and infrastructure.

## Phase 4 — Build
- Make the app boot and deploy early.
- Implement the core vertical slice first.
- Keep the main branch stable.
- Use small commits and clear task ownership.
- Add loading, empty, success, and error states.
- Integrate AI only where it materially improves the solution.

## Phase 5 — Verify
- Typecheck, lint, build, and run relevant tests.
- Test the main user journey from a clean session.
- Validate API failures, missing inputs, and service limits.
- Check responsive layout and accessibility basics.
- Confirm secrets are not committed.
- Record known limitations honestly.

## Phase 6 — Deploy and submit
- Deploy to BREEZEDEPLOY.
- Verify the live URL in a fresh browser session.
- Push all required source to the GitHub repository.
- Give organizers the access they explicitly request.
- Confirm submission links and forms.
- Rehearse the pitch and demo.

## Time allocation principle
Protect time for verification, deployment, and presentation. Do not spend the entire event adding features.
