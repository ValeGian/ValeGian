**AI Tech Lead, LLM Inference Engineer at [Translated](https://translated.com).** I own LLM inference for Lara, our
translation service, and lead the team around it. Day to day: vLLM internals, speculative decoding (Medusa, EAGLE-3,
DSpark, DFlash2), low-precision inference (FP8, NVFP4) with quantization-aware training and distillation (QAT, QAD)
on NVIDIA Hopper and Blackwell GPUs, and the benchmarks that decide what ships.

**Selected open-source work**

- [Hugging Face Transformers](https://github.com/huggingface/transformers) ·
  **[Lara Mini, featured in v5.24.0](https://github.com/huggingface/transformers/pull/50819)**: I'm part of the core team
  behind Translated's open MoE base model, state of the art in its size class
  ([model](https://huggingface.co/translated/Lara-4-Mini-Base), [report](https://arxiv.org/abs/2611.16956)). Also
  merged in [vLLM](https://github.com/vllm-project/vllm/pull/67978); ports to
  [SGLang](https://github.com/sgl-project/sglang/pull/57027) and [TensorRT-LLM](https://github.com/NVIDIA/TensorRT-LLM/pull/23740)
  are in review.
- [vLLM](https://github.com/vllm-project/vllm) ·
  **[Up to 2.2× faster Qwen4 speculative decoding](https://github.com/vllm-project/vllm/pull/75056)**: linear-attention
  prefill left NaN in a KV-cache page that sliding-window layers read. Fixing it gives back over 4× the draft
  acceptance on affected prompts and stops Lara Mini from producing NaN on Ampere GPUs.
- [vLLM Speculators](https://github.com/vllm-project/speculators) ·
  **[Up to 1.9× faster draft-model training](https://github.com/vllm-project/speculators/pull/1556)**: Muon under FSDP2
  runs Newton-Schulz on whole weight matrices instead of their shards.

**Side projects**

- [liteinfer](https://github.com/ValeGian/liteinfer): an LLM inference engine from scratch: paged KV cache, Triton
  paged attention, continuous batching, chunked prefill, CUDA graphs. On PyPI.
- [variantGPT](https://github.com/ValeGian/variantGPT): GPT-2 trained with seven attention variants, from MHA to
  DeepSeek's MLA, under the same budget and compared.

[valegian.github.io](https://valegian.github.io) · [LinkedIn](https://www.linkedin.com/in/valerio-giannini/)
