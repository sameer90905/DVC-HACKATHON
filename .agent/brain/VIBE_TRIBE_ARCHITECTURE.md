# Vibe Tribe — Recommended Architecture

This is a proposed implementation architecture derived from the official brief, not a stack mandated by the organizers.

## Recommendation
Use a 2D isometric-style world rendered in the browser rather than attempting a full 3D engine unless the brief's visuals or team capacity make 3D essential. The PDF describes a full-screen canvas, fixed room footprint, camera angle and lighting; it also explicitly suggests CSS/SVG motion (page 8). A polished spatial 2D/isometric experience is likely faster, more predictable, and easier to keep aligned than true 3D.

## Proposed stack
- Frontend: Next.js + TypeScript.
- World rendering: SVG or Canvas for deterministic tile geometry; CSS for UI and motion. Use a consistent isometric projection.
- Backend: Next.js server routes or a small dedicated API service.
- Database: PostgreSQL for members, businesses, rooms, room versions, votes, links, and moderation.
- Asset storage: object storage for transparent PNG assets and generated previews.
- Validation: Zod/shared schema for API and MCP tool inputs.
- MCP: MCP server adapter exposing room-template and draft-creation tools.
- Hosting: BREEZEDEPLOY as required by event instructions.
- Source: `sameer90905/DVC-HACKATHON` GitHub repository.

## Main modules
1. Full-screen world map and deterministic adjacency graph.
2. Room renderer and room template system.
3. Camera/pan/zoom and mobile gesture controller.
4. Room mainframe interaction and public profile overlay.
5. Public portfolio/deep-link resolver.
6. Authentication, membership, API-key management.
7. MCP server and API-key room creation.
8. PDF art-brief generator.
9. Transparent PNG upload and validation.
10. Draft preview and admin moderation queue.
11. Room versioning and published-version pointer.
12. Voting and room tower height.
13. Seed data for the ten example brands.

## Core data entities
- Member
- BusinessProfile
- Room
- RoomVersion
- RoomAsset
- RoomPlacement (world coordinate, shape, neighbor, connected edge)
- AgentCredential / APIKey
- MCPAccountLink
- Vote
- AdminReview
- PublicProfileSlug

## Important data invariants
- Each room has one canonical shape/template version.
- Placement must connect to an open edge of Tribe Center or an approved neighbor.
- No two rooms overlap.
- Agent-created content is private until approval.
- Only admins can approve/publish.
- Room edits create a new version.
- Public map/profile resolves to the last approved version.
- One active vote per member per room.
- Profile close restores the previous camera state.

## Recommended tile choice
Start with squares as the lowest-risk option. The official brief permits squares, triangles, and hexagons (page 7). Square layout is illustrated in detail on page 10. Implement adjacency as a graph so alternate shapes can be added later without rewriting room lifecycle or profile systems.

## MVP build order
1. Full-screen map with Tribe Center and seeded square rooms.
2. Pan/zoom, hover/tap, select/focus.
3. Mainframe and profile overlay with exact state restoration.
4. Public profile deep link.
5. Owner draft creation and preview.
6. Admin approval/revision workflow and immutable published version.
7. PDF generation and transparent PNG upload/validation.
8. API-key agent route.
9. MCP integration tested with a real MCP client.
10. Voting and tower-height visualization.
11. Responsive polish, deployment and pitch.

## Risks
- MCP integration and auth can consume time; implement and test a real vertical slice early.
- PNG template consistency is a judging-critical path; define the room geometry and export contract before building the upload UI.
- Map interactions must work on touch, not only desktop.
- Public profile deep links and state restoration are easy to overlook.
- Avoid overbuilding optional social features before the four eligibility checks pass.
