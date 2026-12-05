---
name: vibe-tribe-product-engineering
description: Build the Vibe Tribe browser-based business ecosystem from the official challenge brief, including spatial map, connected rooms, profiles, drafts, approvals, voting, mobile exploration, and public sharing.
---
# Vibe Tribe Product Engineering

## Source of truth
Follow `.agent/brain/VIBE_TRIBE_CHALLENGE.md` and the original challenge PDF. Do not silently reinterpret requirements.

## Product model
Vibe Tribe is a shared, full-screen, browser-based world where businesses and creators own rooms connected into a growing neighborhood around Tribe Center.

## Core experience
1. Open a fixed-viewport world map with Tribe Center.
2. Explore by pan and zoom.
3. Hover/tap a room to reveal its identity and affordances.
4. Select a room and move the camera toward it.
5. Enter the room and activate its mainframe.
6. Open the full-width public profile.
7. Close the profile and restore the exact previous map camera/selection state.
8. Open a public profile URL without signing in; center the map on that room with its profile already open.

## Room lifecycle
- Owner/agent creates a private draft.
- Owner previews the room and profile on desktop and mobile.
- Admin approves or returns it with a note.
- Only approved rooms appear publicly.
- Edits create a new pending version; visitors continue seeing the last approved version until the update is approved.

## Non-negotiable design invariants
- One tile shape and footprint for all rooms.
- Consistent camera angle, scale, lighting direction, and edge alignment.
- Customization happens inside the fixed footprint: textures, furniture, props, branding.
- One full-screen canvas; page itself does not scroll.
- Responsive desktop and touch interactions.

## Scope discipline
Build the mandatory room lifecycle and agent routes before optional social features. Optional ideas from page 19 are stretch goals only.
