---
name: ai-integration-engineering
description: Integrate AI models and APIs safely and reliably, including provider selection, prompt design, structured outputs, rate limits, fallbacks, latency, cost, and secret handling.
---
# AI Integration Engineering

## Workflow
1. Confirm that AI is genuinely needed for the core user outcome.
2. Compare available models/providers on capability, latency, cost, availability, terms, and event constraints.
3. Keep provider credentials server-side; never expose secrets in browser code or Git.
4. Define typed input/output schemas and validate model responses.
5. Use concise, task-specific prompts with explicit constraints and output formats.
6. Handle timeouts, rate limits, quota exhaustion, malformed output, and provider errors.
7. Add bounded retries with backoff only for retryable errors.
8. Provide a graceful fallback or clear user-facing failure state.
9. Test with representative, edge-case, and adversarial inputs.

## Required checks
- Secret is not present in client bundle, logs, screenshots, or repository.
- Output is validated before use.
- User can understand when a result is AI-generated.
- Latency and usage are reasonable for a live demo.
- No fabricated citations or unsupported factual claims.

## Guardrails
- Do not hardcode a single provider if a practical fallback is available.
- Do not add AI merely as decoration.
- Do not promise deterministic output from a probabilistic model.
