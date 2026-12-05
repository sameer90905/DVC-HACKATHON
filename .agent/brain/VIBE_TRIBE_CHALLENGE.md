# Vibe Tribe — Official Challenge Brief

Source: `Vibe Tribe.pdf`, 21 pages, supplied by the participant. This file summarizes requirements; consult the PDF for exact wording and visual examples.

## Challenge statement
“Build a world where any business can open a room.” Vibe Tribe is a living ecosystem: approved rooms grow outward from Tribe Center, and visitors discover neighboring businesses, creators, and projects.

## Core world
- Start with Tribe Center on a blank, full-screen canvas.
- As members join, approved rooms grow outward from the plaza.
- New rooms can attach to an open edge of an approved neighbor.
- Keep the experience on one full-screen canvas. Pan or zoom; the page never scrolls.
- A room's mainframe opens its full profile.
- Choose one tile shape: squares, triangles, or hexagons (page 7).
- Keep one footprint, camera angle, and lighting style for every room.
- Agents/businesses customize textures, furniture, props, and branding inside the fixed footprint (page 8).

## Required room/visitor experience
- Tribe Center is the first landmark.
- Approved rooms are placed in the growing neighborhood.
- Desktop: drag to pan; zoom; hover lifts a room and reveals its name; click moves camera closer.
- Click the room's mainframe to open a full-width public profile.
- Close profile and return to the same map position.
- Mobile: swipe to pan, pinch to zoom, tap a room to enter, then tap mainframe.
- Public profile links open without sign-in, center the map on that room, and show its profile already open.
- Profiles include business story, work, updates, contact, and relevant business details. The brief suggests asking for story, audience, problem, price, location, dated user/sales count, featured work, and contact details (page 17).
- Voting: one vote per member; can change vote. Net votes affect room tower height in the example (page 16).

## Mandatory eligibility checks — ALL FOUR MUST PASS
The brief says all four checks must work for eligibility to win (pages 6 and 20):
1. MCP: connect an MCP-compatible agent to the Vibe Tribe server and have it create a room.
2. API key: an agent sends room data with its API key and creates a room.
3. PDF: download the room design brief for an agent.
4. Transparent PNG: upload the generated room artwork.
Each route must produce a **private draft**. The PDF says the three agent-building routes unlock after a real MCP or API-key connection; judges will test MCP, API-key access, PDF download, and transparent PNG upload.

## Draft, approval, and publishing
- Agent/owner creates a private preview/draft.
- Admin reviews room and profile on desktop and mobile.
- Admin approves or returns it with a note.
- Future edits go through the same review.
- Visitors keep seeing the last approved version while an update is pending (page 9).
- Agent paths must not publish directly.

## Starter map
If seeding a starter map, use the ten example projects listed on page 5:
CoLateral, breezedeploy, TOMMYYIPXYZ, VITAL, DollarVibeClub, B2G Pomodoro, NovaFront, Hey Quad, YipLabs.be, Vestige.
The brief says Tommy's YouTube channel and DollarVibeClub are separate destinations.
Page 10 describes eight rooms touching the plaza, YipLabs.be joining the lower edge, and Vestige connecting to breezedeploy and VITAL above.

## Optional feature ideas
Page 19 lists optional social, sharing, donations/support, exploration, work-showcase, and community features. These are stretch goals only after all mandatory checks and core map/profile lifecycle work.

## Handover and judging
- Submit a live demo and GitHub repository with setup and deployment steps (page 20).
- Give Tommy and every judge member and admin test access.
- Judges create drafts with their own MCP agents and API keys, download the PDF, and upload a transparent PNG.
- Show all three routes and admin approval.
- If seeding the map, use the ten demo projects.
- On desktop and phone, open a shared profile link, close it on the map, and reopen it from the room.

## Participant access and ownership — READ CAREFULLY
Page 3 says participants must sign the hackathon rules using the approved participant account to access the briefing and submit.
Page 3 and page 20 state that if the participant wins, DollarVibeClub takes ownership of the entry, including code, concept, design, and original assets; it can develop, deploy, and sell the project. The winner must hand over the GitHub repository and third-party licenses. The organizers say they are open to discussing long-term work and possible co-ownership later, but this is not stated as guaranteed.
The participant should read and understand the rules before signing. Do not treat possible future co-ownership as a promise.

## Unspecified / clarify from organizers
- Exact event duration and final submission deadline.
- Exact API authentication and rate-limit contract.
- MCP transport/protocol version and connection instructions.
- Exact room tile dimensions and accepted PNG pixel dimensions/file size.
- Whether a particular tile shape is preferred; the brief permits three.
- Whether any backend, database, or hosting constraints beyond BREEZEDEPLOY apply.
- Exact admin/judge account provisioning procedure.
- Whether external model/API usage is restricted or sponsored.
