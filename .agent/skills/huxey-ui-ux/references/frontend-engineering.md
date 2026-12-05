# Frontend Engineering Guardrails

- Inspect and follow the existing stack before changing architecture.
- Keep TypeScript types meaningful; avoid `any` as an escape hatch.
- Validate external and user-provided data at boundaries.
- Keep secrets and privileged operations server-side.
- Use semantic HTML and accessible component primitives.
- Avoid unnecessary dependencies and oversized client bundles.
- Lazy-load expensive visual assets and 3D scenes.
- Avoid unnecessary re-renders and unstable component identities.
- Handle loading, errors, empty data, and network failure.
- Keep CSS and component abstractions maintainable.
- Run the project's typecheck, lint, tests, and production build when available.
- Do not claim checks passed unless the commands actually completed successfully.
