---
title: Inference Is Becoming a System
deck: The economics of generation now depend on the division of work between accelerators, memory and networks.
category: Inference
date: 2026-12-03
---

The familiar picture of an AI model as a single program running on a single machine is becoming less useful as a description of commercial inference. A request can pass through several distinct computational stages. Their requirements differ, and so do the costs of operating them.

Prompt processing, often called prefill, transforms the input into the internal state needed for generation. Decoding produces successive output tokens. The first stage can exploit parallel computation over the prompt; the second must respect the sequential dependencies of autoregressive generation. Long contexts also create substantial demands on memory and data movement.

On 9 September 2026, NVIDIA described a serving architecture that separates multimodal encoding, prefill and decoding. In November, Cerebras announced a disaggregated inference offering that uses GPUs for prompt processing and its own systems for generation. These are vendor descriptions rather than neutral comparisons of every competing system. Together they illustrate the increasing specialisation of inference infrastructure.

Separating stages creates a different engineering problem. Intermediate state must travel between machines, queues must remain balanced, and the latency of moving data can offset gains from specialised hardware. Under light traffic, a combined system may be preferable; under heavier or more heterogeneous traffic, separate resource pools may be advantageous.

The relevant unit of performance is consequently not just tokens per second. Time to first token, time between tokens, tail latency, memory consumption, request length and the proportion of requests completed within a service target all describe different aspects of the same system.

MLCommons' September 2026 inference release includes an agentic workload among its new tests. This matters because a single user task may involve several model calls rather than one uninterrupted response. A machine that is efficient at isolated generation is not necessarily equally efficient in a workflow with repeated prompts and variable output lengths.

The emergence of specialised serving architectures is therefore best understood as an evolution in computer systems. The economic value of an accelerator depends increasingly on the software, memory, networking and workload that accompany it. Comparisons between systems are meaningful only when their service conditions and model quality are comparable.

## Sources

- [NVIDIA, When to Use Encode-Prefill-Decode Disaggregation, 9 September 2026](https://developer.nvidia.com/blog/when-to-use-encode-prefill-decode-disaggregation-to-accelerate-multimodal-model-serving/)
- [Cerebras, Cerebras Launches Disaggregated Inference, November 2026](https://www.cerebras.ai/blog/cerebras-launches-disaggregated-inference)
- [MLCommons, MLPerf Inference v6.1, September 2026](https://mlcommons.org/2026/09/mlperf-inference-v6-1-results/)
