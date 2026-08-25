# Qwen3.8-27B DFlash2 for TensorRT-LLM

[![Documentation](https://img.shields.io/badge/docs-GitHub%20Pages-blue)](https://consullo-public.github.io/qwen38-dflash2-tensorrt-llm/)
[![License](https://img.shields.io/badge/license-Apache--2.0-green)](LICENSE)
[![Release](https://img.shields.io/github/v/release/Consullo-Public/qwen38-dflash2-tensorrt-llm?display_name=tag)](https://github.com/Consullo-Public/qwen38-dflash2-tensorrt-llm/releases)

Reproducible installation and evaluation for high-throughput Qwen3.8-27B inference on NVIDIA Blackwell consumer GPUs using TensorRT-LLM, NVFP4, and optional DFlash2 speculative decoding.

> [!IMPORTANT]
> This repository is being prepared for its first validated release. Do not use an untagged commit as a production installer. A release becomes supported only after its public-only clean-install procedure and concurrency evaluation pass on `minsky`.

Automated agents should read the repository map in [llms.txt](llms.txt) and the actionable instructions in [AGENTS.md](AGENTS.md) before proposing installation, release, or benchmark changes.

## Purpose

The project aims to increase effective Blackwell hardware utilization for a popular, relatively small 27-billion-parameter model by combining:

- hardware-accelerated NVFP4 target and draft execution;
- DFlash2 speculative decoding and private-cache attention;
- Blackwell SM120 attention and KV-cache corrections;
- request-shape-aware CUDA graph execution; and
- a measured concurrency policy rather than a fixed, untested default.

The patched TensorRT-LLM repository remains useful when DFlash2 is disabled: target-model NVFP4 loading and Blackwell `nvfp4_gemm` execution are independent of speculation. The target-only chief-application profile retains hardware-backed NVFP4 prefill while reclaiming DFlash VRAM for KV capacity. This native path was unavailable for this checkpoint in the evaluated vLLM deployment; that finding does not imply that vLLM lacks NVFP4 support for every model.

See the [MEDIUM configuration policy](docs/configuration-policy.md) and its machine-readable [`medium-policy.json`](config/medium-policy.json). Policy applies for the server lifetime and therefore to the entire batch, not individual requests.

“Full hardware utilization” is a project objective, not an assertion that every Blackwell execution unit is saturated for every request shape. Releases report the exact mechanisms, environment, and measured utilization evidence.

## Repository map

| Repository | Role |
|---|---|
| [`Consullo-Public/TensorRT-LLM`](https://github.com/Consullo-Public/TensorRT-LLM) | TensorRT-LLM source patches and concurrency evaluation suite |
| [`Consullo-Public/flash-attention`](https://github.com/Consullo-Public/flash-attention) | Blackwell/CUDA 13 inference build patches |
| This repository | Installer, immutable artifact manifest, service configuration, operations, and release documentation |
| [`Consullo-Public/tensorrttop`](https://github.com/Consullo-Public/tensorrttop) | Optional live inference monitoring |

Upstream DFlash remains at [`z-lab/dflash`](https://github.com/z-lab/dflash). Model weights remain on Hugging Face and are pinned by immutable revision in each release manifest.

## Reference performance and request-shape policy

The current private production baseline on a GeForce RTX 5090 is 15 concurrent requests with a median aggregate decode rate of 1126.77 tokens/second, compared with 770.46 tokens/second for the target-only control under the recorded workload. These numbers are reference evidence, not a guarantee for other prompts, output lengths, software versions, or hardware.

The first public release must reproduce at least 95% of the DFlash2 reference median (1070.43 tokens/second), without OOM, lost requests, server death, or persistent KV-cache leakage.

The short-context reference is not the chief-application default. Five-trial production-shaped measurements select target-only at batch 15 for 3,200–4,000-token inputs. At 16,000 tokens, target-only batch 8 and DFlash2 batch 2 were within 0.06% aggregate throughput, below the 3% policy threshold, so target-only remains the baseline. DFlash2 K6 is the alternate for application runs dominated by short input and long decode.

### Production-shaped prefill and decode throughput

The following values are five-trial medians from one GeForce RTX 5090. Each row states the exact post-chat-template input size and the largest capacity-qualified batch tested for that profile. Outputs were fixed at 128 tokens per request for 3,200–4,000-token inputs and 64 tokens for the 16,000-token input.

| Input context (tokens/request) | Profile | Batch size | Aggregate NVFP4 GPU prefill (tok/s) | Aggregate decode (tok/s) |
|---:|---|---:|---:|---:|
| 3,200 | Target-only | 15 | 9,110.49 | **256.64** |
| 3,200 | DFlash2 K6 | 4 | 11,583.50 | 226.71 |
| 3,900 | Target-only | 15 | 10,670.58 | **223.55** |
| 3,900 | DFlash2 K6 | 4 | 11,825.65 | 186.29 |
| 4,000 | Target-only | 15 | 10,886.04 | **218.76** |
| 4,000 | DFlash2 K6 | 4 | 12,098.23 | 195.42 |
| 16,000 | Target-only | 8 | 8,792.05 | 29.03 |
| 16,000 | DFlash2 K6 | 2 | 9,032.26 | 29.05 |

Aggregate GPU prefill throughput is derived per trial as `(batch size × input tokens) / sum(recorded GPU context-forward duration)` and then medianed across the five trials. It isolates the hardware context-forward work; it is not TTFT and excludes queueing, transport, chunk scheduling gaps, and first-token work. Aggregate decode throughput is total generated tokens divided by synchronized batch wall time. See the [raw results, methodology, latency percentiles, and NVFP4 confirmation](https://github.com/Consullo-Public/TensorRT-LLM/tree/codex/public-landing/examples/consullo/qwen38_dflash2/results/minsky-rtx5090-2026-08-25-policy-learning).

## Release qualification

Every supported release must pass:

1. A source and artifact provenance audit.
2. A build from the tagged public sources.
3. A clean installation using public URLs only.
4. API, restart, boot-persistence, and rollback tests.
5. Target-only and DFlash2 controls.
6. A concurrency sweep through 15 requests and five full trials at the selected optimum.
7. Artifact, environment, model-revision, memory, and raw-result capture.

See the [release qualification plan](docs/release-qualification.md).

## Compatibility

The initial release target is:

| Component | Initial qualification target |
|---|---|
| GPU | NVIDIA GeForce RTX 5090, SM120 |
| Model | Qwen3.8-27B NVFP4 |
| Draft | Qwen3.8-27B DFlash2, NVFP4 draft path |
| CUDA | CUDA 13 generation |
| Python | Python 3.12 |
| Server API | TensorRT-LLM OpenAI-compatible server |

Exact driver, CUDA, PyTorch, TensorRT-LLM, FlashAttention, checkpoint revisions, and SHA-256 hashes belong in the release manifest. This table will expand only after measured qualification.

## Security and support

This is a community-maintained Consullo project. It is not supported or endorsed by NVIDIA, Alibaba/Qwen, Z Lab, or the upstream TensorRT-LLM and FlashAttention maintainers.

- Review [SECURITY.md](SECURITY.md) before reporting a vulnerability.
- Use [GitHub Discussions](https://github.com/Consullo-Public/qwen38-dflash2-tensorrt-llm/discussions) for installation and performance questions.
- Use [GitHub Issues](https://github.com/Consullo-Public/qwen38-dflash2-tensorrt-llm/issues) for reproducible defects and benchmark submissions.

## License and attribution

Consullo-authored material in this repository is licensed under Apache-2.0. Components downloaded or built by the installer retain their own licenses. A release manifest must link every component to its source, license, commit, and artifact hash.
