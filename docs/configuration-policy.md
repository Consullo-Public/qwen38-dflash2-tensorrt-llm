# MEDIUM configuration policy

## Policy boundary

Select one inference profile for the lifetime of the TensorRT-LLM server. DFlash2 is not a per-request flag: draft weights, private caches, scheduler state, and CUDA graphs affect the entire live batch. Drain requests and restart the server when changing profiles.

The machine-readable source is [`config/medium-policy.json`](../config/medium-policy.json).

## Learned profiles

| Application workload | Profile | Input envelope | Application concurrency | Learned reason |
|---|---|---:|---:|---|
| Chief application, typical | Target-only | 3,200–4,000 input; 16,384 maximum | 15 | Highest aggregate throughput at 3.2K, 3.9K, and 4K |
| Chief application, sustained source-heavy | Target-only | approximately 16,000 input | 8 | Same aggregate throughput as DFlash within 0.06%, with four times its safe concurrency |
| Short input, decode-heavy | DFlash2 K6 | approximately 90 input / 512 output; 1,024 maximum input | 15 | K6 improved batch-15 short-shape throughput by 8.49% over K7 |

At short-shape batch 12, K4 was the measured draft-length winner. Because draft length is an engine profile, an application that remains at batch 12 should run a separately rendered K4 profile; it should not toggle K4/K6 within live batches.

The policy learner changes a recommendation only after at least five failure-free trials exceed a 3% absolute aggregate-throughput effect. Raw evidence and methodology are published in the [TensorRT-LLM policy-learning results](https://github.com/Consullo-Public/TensorRT-LLM/tree/codex/public-landing/examples/consullo/qwen38_dflash2/results/minsky-rtx5090-2026-08-25-policy-learning).

## Target-only TensorRT-LLM settings

The chief profile uses:

- `max_input_len: 16384`;
- `--max_seq_len 32768`;
- `--max_batch_size 15`;
- `--max_num_tokens 4096`;
- FP8 KV cache;
- CUDA graph sizes `1,2,4,8,12,15`; and
- no `speculative_config` block.

The Java caller must use the same 32,768-token total context when calculating prompt/completion budgets. For a sustained all-16K workload, reduce application admission to eight even though the server retains a maximum batch setting of fifteen.

## Why the patched TensorRT-LLM still matters without DFlash2

DFlash2 is optional speculative decoding. The target model's NVFP4 loader and Blackwell GEMM execution are independent of it. On the RTX 5090, TensorRT-LLM selected `trtllm::nvfp4_gemm::gemm` during startup, confirming hardware-backed target linear layers during prefill and decode. A target-only process therefore retains native NVFP4 prefill while reclaiming DFlash draft and private-cache VRAM for target KV capacity.

This was the native NVFP4 prefill path unavailable for this Qwen3.8 checkpoint in the evaluated vLLM deployment. The conclusion is checkpoint- and runtime-specific; it does not claim that vLLM lacks NVFP4 support for every model. Attention, normalization, sampling, and other non-GEMM operations are not NVFP4 GEMMs.
