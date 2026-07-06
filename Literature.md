!! Important, before putting literature into list Verify validity: 
i.e verify author, the research institution, the publication or if they have a github  !! 

!! please use the predefined structure for the links !!

# Benchmarking

- [Qwen 3 Technical Report](https://arxiv.org/html/2505.09388v1)
- [SmolLM2: When Smol Goes Big](https://arxiv.org/html/2502.02737v1)

# Quantization 

-  [Assessing Safety Risks and Quantization-aware Safety Patching for Quantized Large Language Models](https://openreview.net/pdf?id=jywq7qJLt5) supports the hypothesis that safety evals show less robustness than utility evals for quantization. In Section 3.2 this is shown. [

- [A Systematic Evaluation of On-Device LLMs: Quantization,
Performance, and Resources](https://arxiv.org/pdf/2505.15030)
One evaluation of Quantized LLM performance (GGUF format)
They compared models of different size with different GGUF quantization configurations on different benchmarks.

- [Alignment Collapse Under KV Cache Quantization](https://arxiv.org/pdf/2606.09864) argue that activation quantization of the KV Cache can destroy safety alignment while maintaining perplexity

- [An Empirical Study of Qwen3 Quantization](https://arxiv.org/pdf/2505.02214v1) Analyses performance of Qwen3 under a wide range of quantization types

- [The Impact of Inference Acceleration on Bias of LLMs](https://arxiv.org/pdf/2410.22118) (Zafar paper from lecture) Analyzes the impact of AWQ, INT4, INT8 on LLaMA-2, Mistral and LLaMA-3.1. **AWQ increases bias the most consistently. **

- [Quantization-Based Jailbreaking Vulnerability Analysis](https://ieeexplore.ieee.org/document/11105403/) Studies Llama-8B. It concludes that more aggressive quantization is easier to jailbreak. 

# Evaluation

# Interpretability
- [On Early Detection of Hallucinations in Factual Question Answering)[https://arxiv.org/pdf/2312.14183] TSNE to visualize latent space

- [A Mechanistic Analysis of Looped Reasoning Language Models)[https://arxiv.org/pdf/2604.11791] PCA for looped transformers latent space