# Vibe Tribe — Acceptance and Judge Test Plan

## Eligibility gate — all must pass
- [ ] Real MCP-compatible agent connects to the Vibe Tribe MCP endpoint.
- [ ] Agent is linked to the correct member account.
- [ ] Agent creates a private room draft through MCP.
- [ ] API-key authenticated agent creates a private room draft.
- [ ] Invalid/expired API key is rejected.
- [ ] PDF room brief downloads successfully and contains the current template specification.
- [ ] Valid transparent PNG uploads and previews inside the room footprint.
- [ ] Invalid/opaque/wrong-dimension/corrupt PNG is rejected with a useful error.
- [ ] All creation paths produce private drafts, never public rooms.

## Room lifecycle
- [ ] Owner can see only their own drafts unless admin.
- [ ] Owner can preview on desktop and mobile.
- [ ] Admin can see pending drafts.
- [ ] Admin can approve a draft.
- [ ] Admin can return a draft with a note.
- [ ] Approved room appears on public map.
- [ ] Edit to approved room creates a pending version.
- [ ] Public visitor still sees previous approved version during review.
- [ ] Approved revision becomes public only after admin approval.
- [ ] Agent cannot approve or publish.

## World map
- [ ] Starts at Tribe Center.
- [ ] Approved rooms attach to open edges.
- [ ] No overlaps or invalid adjacency.
- [ ] Pan and zoom work with mouse.
- [ ] Swipe and pinch work on mobile.
- [ ] Hover/tap reveals room identity.
- [ ] Selecting room moves camera without page navigation.
- [ ] Mainframe opens full-width profile.
- [ ] Closing profile restores exact camera position and zoom.
- [ ] Map viewport remains fixed; page does not scroll.

## Public profiles
- [ ] Shared profile URL works while signed out.
- [ ] Deep link centers map on the correct room and opens profile.
- [ ] Close profile and reopen it from the room.
- [ ] Profile has story, work, updates, contact and business details.

## Voting
- [ ] One vote per member per room.
- [ ] Vote can be changed.
- [ ] Net votes update tower height according to the chosen documented rule.
- [ ] Anonymous users cannot bypass vote limits.

## Handover
- [ ] Live BREEZEDEPLOY URL works in a fresh browser session.
- [ ] GitHub repository contains source and setup/deployment instructions.
- [ ] Tommy, judges, and admins have the requested test access.
- [ ] Demo is rehearsed on desktop and phone.
