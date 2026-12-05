---
name: room-asset-pipeline
description: Build the Vibe Tribe room design handoff pipeline, including a downloadable PDF art brief, transparent PNG upload, validation, preview, and consistent tile rendering.
---
# Room Asset Pipeline

## Required handoff
The challenge requires a downloadable room brief PDF and a transparent PNG upload. Judges will exercise both (official brief pages 6 and 20).

## PDF brief
Include:
- Chosen tile shape and exact footprint/template dimensions.
- Required camera angle, projection, scale, lighting direction, and edge alignment.
- Safe area and transparent background requirements.
- Branding, props, furniture, and room identity fields.
- Export format, dimensions, and file-size limits.
- A stable room/draft identifier and template version.

## PNG upload
- Accept only supported PNG files.
- Verify actual alpha transparency where required.
- Validate dimensions, file size, color mode, and image decoding.
- Reject malformed, oversized, or mismatched assets with clear errors.
- Preview the uploaded art inside the canonical tile footprint before draft submission.
- Store original and normalized asset versions; preserve transparency.
- Never trust filename or client-supplied MIME type alone.

## Consistency
Every room uses the same footprint, camera angle, lighting and tile boundary. User creativity is inside that template.

## Testing
Test transparent PNG, opaque PNG, wrong dimensions, corrupted image, oversized file, wrong shape, and a valid end-to-end PDF-download-to-PNG-upload workflow.
