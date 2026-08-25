# Repository agent instructions

## Scope

These instructions apply throughout `Consullo-Public/qwen38-dflash2-tensorrt-llm`. Read `llms.txt`, `README.md`, and `docs/release-qualification.md` before making changes. Explicit user instructions, licenses, protected-branch rules, and security policy take precedence.

## Mission

Build the public, reproducible installer and operations layer for Qwen3.8-27B inference on NVIDIA Blackwell consumer GPUs using TensorRT-LLM, an NVFP4 target, an NVFP4 DFlash2 draft transformer, and the Consullo FlashAttention build.

The distribution must allow a downloader to install, verify, operate, benchmark, and roll back the stack without access to private Consullo repositories or historical local artifacts.

## Current state

- The repository currently contains documentation and governance scaffolding.
- No installer, wheel, container, or release tag is qualified.
- Do not add placeholder download links that appear usable.
- Do not label an artifact production-ready until the entire public-only qualification gate passes.

## Authority map

- TensorRT-LLM source and evaluation: `Consullo-Public/TensorRT-LLM`.
- FlashAttention source and wheel build: `Consullo-Public/flash-attention`.
- DFlash research source: `z-lab/dflash`.
- Model weights: immutable Hugging Face revisions.
- Monitoring: `Consullo-Public/tensorrttop`.
- Installation, composition, service management, manifests, and rollback: this repository.

Never duplicate source authority across repositories. Link to the tagged source and record its hash.

## Required development sequence

1. Define the affected acceptance criterion.
2. Inspect the current release manifest and source tags.
3. Make the smallest reversible change.
4. Add deterministic validation before integration testing.
5. Test failure and rollback behavior, not only success.
6. Update README, Pages documentation, manifest schema, and troubleshooting together.
7. Commit through a protected branch and a reviewable pull request unless an authorized administrator is performing initial repository setup.

## File and script standards

### Shell

- Use Bash with `#!/bin/bash` and `set -euo pipefail` unless a documented portability constraint applies.
- Quote variables, validate every path, and avoid unresolved globs in destructive operations.
- Require explicit versioned install roots; never overwrite an existing production tree.
- Provide `--help`, clear error messages, nonzero failure exits, and idempotent behavior.
- Never print secrets or complete environment-variable values.

### Python

- Prefer the standard library for bootstrap and verification tools.
- Use type hints, `pathlib`, explicit timeouts, structured JSON, and specific exception handling.
- Validate schemas and fail closed on missing hashes or mutable URLs.
- Do not record GPU UUIDs, access tokens, private paths, prompts, or generated content in public artifacts.

### YAML, JSON, and manifests

- Keep JSON machine-readable and version every schema.
- Pin complete source commits and Hugging Face revisions, not branches.
- Record artifact size, SHA-256, source URL, license, build environment, and SBOM.
- Parameterize users, paths, ports, cache directories, and service names.
- Never silently ignore an unknown field that changes installation behavior.

### Systemd

- Use templates or environment files rather than hardcoded home directories.
- Bind the inference API only to the documented interface.
- Include startup, shutdown, restart, health, boot-persistence, and rollback instructions.
- Avoid restart loops that obscure deterministic configuration or checkpoint failures.

## Security requirements

- Verify every downloaded artifact before execution or installation.
- Use HTTPS public release URLs and immutable tags.
- Treat model loading, shell execution, service units, and remote URLs as security boundaries.
- Do not use a public pull request with a privileged self-hosted runner.
- Do not commit credentials, private endpoints, private repository names, GPU UUIDs, checkpoints, runtime backups, logs containing prompts, or locally generated wheels without public tagged sources.
- Report supply-chain, command-injection, service-exposure, or arbitrary-code-execution findings privately under `SECURITY.md`.

## Installation invariants

- Preflight must complete before modifying service state.
- Installation uses a new versioned directory.
- Current production content is moved aside recoverably, never deleted.
- Artifact and model hashes are verified before activation.
- Repeating installation produces the same result without duplicate units or configuration drift.
- Rollback is prepared and verified before boot persistence is enabled.
- Uninstall removes only explicitly installed versioned paths and units.

## Benchmark and release evidence

- Reference GPU: NVIDIA GeForce RTX 5090, Blackwell SM120.
- Historical input context: 102–104 tokens per request.
- Forced output: 512 tokens per request.
- Historical optimum: 15 simultaneous requests.
- DFlash2 median: 1126.77 aggregate decode tok/s.
- Target-only median: 770.46 aggregate decode tok/s.
- Public-release acceptance floor: 1070.43 aggregate decode tok/s at 15 requests.

Every release report must include raw trials, failures, environment, source tags, hashes, model revisions, peak memory, acceptance behavior, and target-only control. Never report only the best run or omit context length.

## Minsky operational boundary

GPU testing on `minsky` requires explicit owner coordination and exclusive access. Before touching the running stack:

1. Capture services, source commits, runtime hashes, packages, configuration, checkpoints, baseline throughput, and peak memory.
2. Confirm a timestamped recovery destination and rollback commands.
3. Stop and disable the service only within the coordinated window.
4. Delete nothing.

If qualification fails, restore the prior stack and verify health before ending the maintenance window.

## Verification before merge

- Check formatting and syntax for every modified script and workflow.
- Run unit tests without GPU where possible.
- Exercise installer dry-run and invalid-input paths.
- Verify that all README commands work in a clean environment.
- Verify Pages build and every public link.
- Scan for credentials, private absolute paths, backup files, model weights, and untracked binaries.
- Confirm license and notice coverage for every component.

## Documentation discipline

- Lead with current support status and exact compatibility.
- Distinguish historical evidence from release-qualified results.
- State that the project is community maintained and not endorsed by upstream organizations.
- Keep `README.md`, `llms.txt`, `AGENTS.md`, Pages content, and release manifests consistent.
- Do not use “full Blackwell utilization” as a verified claim without a defined utilization measure and evidence.

