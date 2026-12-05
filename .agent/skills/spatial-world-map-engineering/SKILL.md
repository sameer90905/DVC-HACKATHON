---
name: spatial-world-map-engineering
description: Implement a performant full-screen spatial world map with isometric room tiles, deterministic neighbor placement, pan/zoom, selection, camera focus, and mobile gestures.
---
# Spatial World Map Engineering

## Initial recommendation
Use the square tile layout from page 10 for the first implementation unless the team has a strong, tested reason to choose triangles or hexagons. The brief permits squares, triangles, or hexagons (page 7). Square adjacency is the simplest to implement and validate quickly.

## Requirements
- Fixed viewport with no document scrolling.
- Tribe Center is the initial landmark on an otherwise empty canvas.
- Approved rooms attach to a free edge of Tribe Center or an approved neighbor.
- Persist a deterministic grid/graph coordinate and the edge used for attachment.
- Prevent overlaps and invalid placements.
- Support drag-to-pan, zoom controls, desktop pointer interaction, mobile swipe and pinch.
- Hover lifts a tile slightly and reveals its name; touch provides an equivalent tap interaction.
- Selecting a room moves the camera in place; it does not navigate away from the world.
- Opening and closing a profile preserves map center, zoom, and selected room.
- Shared profile URLs initialize the map centered on the target room with profile open.

## Architecture
Separate:
1. World graph / adjacency model.
2. Tile geometry and projection.
3. Camera transform and gesture controller.
4. Room rendering and interaction state.
5. Profile overlay state.

Keep world coordinates independent of screen pixels. Use deterministic placement so refreshes and different devices show the same neighborhood.

## Validation
Test edge adjacency, overlap prevention, pan/zoom bounds, selection, profile restoration, deep links, touch gestures, and large seeded maps.
