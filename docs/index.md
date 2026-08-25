# Qwen3.8-27B Blackwell inference

This site documents Consullo's reproducible TensorRT-LLM and DFlash2 distribution for high-throughput Qwen3.8-27B NVFP4 inference on NVIDIA Blackwell consumer GPUs.

## Documentation

- [Release qualification](release-qualification.md)
- [MEDIUM configuration policy](configuration-policy.md)
- [Machine-readable policy](../config/medium-policy.json)
- [Public repository](https://github.com/Consullo-Public/qwen38-dflash2-tensorrt-llm)
- [Patched TensorRT-LLM fork](https://github.com/Consullo-Public/TensorRT-LLM)
- [Patched FlashAttention fork](https://github.com/Consullo-Public/flash-attention)

The first release is pending clean-install reproduction on `minsky`. Installation commands and binary links will be published only after that gate passes. DFlash2 is an optional workload profile; the patched TensorRT-LLM target-only profile still provides the checkpoint-specific Blackwell NVFP4 prefill path.
