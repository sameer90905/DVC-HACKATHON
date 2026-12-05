---
name: room-moderation-versioning
description: Implement Vibe Tribe private drafts, admin review, approval or revision notes, public publishing, and immutable approved versions while edits are pending.
---
# Room Moderation & Versioning

## Required lifecycle
`draft -> submitted -> approved | changes_requested -> revised draft -> submitted`

- Agent-created rooms always start private.
- Owners can preview their draft on desktop and mobile.
- Admins can inspect the room art and profile before approval.
- Admin can approve or return with a specific note.
- Only approved rooms are placed on the public world map.
- Editing an approved room creates a new pending version.
- Public visitors continue seeing the last approved version while a newer version is under review.

## Data model
Use separate room identity and room-version records. Each version should record:
- version number
- content and asset references
- status
- creator/actor
- created/submitted/reviewed timestamps
- reviewer and review note

The room points to a `current_published_version_id` and optionally a `pending_version_id`.

## Authorization
- Owner can edit own drafts and submit revisions.
- Admin can review and approve.
- Public visitor can read only approved/published versions.
- Agent can create drafts but cannot approve or publish.
- Enforce authorization on the server, not only in the UI.

## Tests
Verify unauthorized access, owner isolation, draft privacy, admin review, revision notes, old published version continuity, and publication after approval.
