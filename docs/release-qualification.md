# Release qualification

## Objective

Prove that an external downloader can install and evaluate the tagged stack using only public repositories, public release artifacts, and pinned Hugging Face revisions.

## Coordinated `minsky` procedure

GPU work begins only after the owner grants an exclusive maintenance window.

1. Record the active services, source commits, runtime-file hashes, package metadata, configuration, model revisions, five-trial throughput baseline, and peak GPU memory.
2. Stop and disable the production inference unit.
3. Move the current runtime, virtual environment, configuration, and unit files into a timestamped recovery directory. Delete nothing.
4. Install into new paths from public URLs only and verify all hashes.
5. Run install, idempotency, API smoke, service restart, boot persistence, failure-reporting, uninstall, and rollback checks.
6. Verify target-only support for 16,384 input tokens, 32,768 total sequence tokens, and hardware-backed NVFP4 prefill.
7. Run target-only and DFlash2 concurrency sweeps through their policy-qualified request shapes.
8. Run five complete trials at each selected optimum and emit versioned raw JSON plus a Markdown summary.
9. Qualify the short/decode-heavy DFlash profile only if it reaches at least 1070.43 aggregate decode tokens/second at 15 concurrent requests and has no OOM, lost request, server death, or persistent KV-cache leak.
10. Qualify the chief target-only profile separately at exact 3,200, 3,900, 4,000, and 16,000-token prompts, using the effect threshold in `config/medium-policy.json`.
11. Leave the public installation in production only if every applicable gate passes. Otherwise restore the timestamped prior stack and verify its health.

This is a same-host clean-install reproduction. An independent RTX 5090 reproduction remains desirable after the first release.
