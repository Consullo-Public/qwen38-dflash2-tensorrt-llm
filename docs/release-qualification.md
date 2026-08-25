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
6. Run target-only and DFlash2 concurrency sweeps through 15 requests.
7. Run five complete trials at the selected optimum and emit versioned raw JSON plus a Markdown summary.
8. Accept the release only if it reaches at least 1070.43 aggregate decode tokens/second at 15 concurrent requests and has no OOM, lost request, server death, or persistent KV-cache leak.
9. Leave the public installation in production only if every gate passes. Otherwise restore the timestamped prior stack and verify its health.

This is a same-host clean-install reproduction. An independent RTX 5090 reproduction remains desirable after the first release.

