# Qwen3.8-27B DFlash2 for TensorRT-LLM

[![Documentation](https://img.shields.io/badge/docs-GitHub%20Pages-blue)](https://consullo-public.github.io/qwen38-dflash2-tensorrt-llm/)
[![License](https://img.shields.io/badge/license-Apache--2.0-green)](LICENSE)
[![Release](https://img.shields.io/github/v/release/Consullo-Public/qwen38-dflash2-tensorrt-llm?display_name=tag)](https://github.com/Consullo-Public/qwen38-dflash2-tensorrt-llm/releases)

Reproducible installation and evaluation for high-throughput Qwen3.8-27B inference on NVIDIA Blackwell consumer GPUs using TensorRT-LLM, NVFP4, and DFlash2 speculative decoding.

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

“Full hardware utilization” is a project objective, not an assertion that every Blackwell execution unit is saturated for every request shape. Releases report the exact mechanisms, environment, and measured utilization evidence.

## Repository map

| Repository | Role |
|---|---|
| [`Consullo-Public/TensorRT-LLM`](https://github.com/Consullo-Public/TensorRT-LLM) | TensorRT-LLM source patches and concurrency evaluation suite |
| [`Consullo-Public/flash-attention`](https://github.com/Consullo-Public/flash-attention) | Blackwell/CUDA 13 inference build patches |
| This repository | Installer, immutable artifact manifest, service configuration, operations, and release documentation |
| [`Consullo-Public/tensorrttop`](https://github.com/Consullo-Public/tensorrttop) | Optional live inference monitoring |

Upstream DFlash remains at [`z-lab/dflash`](https://github.com/z-lab/dflash). Model weights remain on Hugging Face and are pinned by immutable revision in each release manifest.

## Reference performance

The current private production baseline on a GeForce RTX 5090 is 15 concurrent requests with a median aggregate decode rate of 1126.77 tokens/second, compared with 770.46 tokens/second for the target-only control under the recorded workload. These numbers are reference evidence, not a guarantee for other prompts, output lengths, software versions, or hardware.

The first public release must reproduce at least 95% of the DFlash2 reference median (1070.43 tokens/second), without OOM, lost requests, server death, or persistent KV-cache leakage.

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
