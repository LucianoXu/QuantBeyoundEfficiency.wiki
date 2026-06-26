
# Research Questions

**RQ1:** In what way do quantization methods impact models beyond standard benchmarks, such as bias, trustworthiness, and counterfactual generation?

Standard benchmarks such as accuracy in GSM8K have been well studied. The impact of inference acceleration on bias has been evaluated by [Kirsten et al.](https://arxiv.org/pdf/2410.22118), but since we are studying different models and methods, this would still be interesting research. Furthermore, we could test benchmarks such as [JailbreakBench](https://jailbreakbench.github.io/) or [Emergent Misalignment through ICL](https://arxiv.org/abs/2510.11288). Or compare the models capability to generate valid counterfactuals. 

**RQ2:** Why do some benchmarks remain consistent with quantization, while others fall? 
H1: Memorization => Test via perturbation
H2: Inherent capability gap

**RQ2:** Does the gap between commonly known pure performance benchmarks and benchmarks that test more edge cases/subtle behaviour change while comparing the different quantization methods? 

If such a gap exists, this would support the current belief that many model providers are specifically training models to perform better on commonly used datasets. 

To answer the research question 2 we can also perform benchmarks with int4 to observe if the gap between the standard inference and unexplored benchmark increases. The hypothesis being that model are more likely to be finetuned on common performance benchmarks. If that was the case, then we could notice a gap increase between int4 and int8 compared to int8 and bf16. Maybe the "memorized" performance benchmark knowledge would be more stable to the higher degradation than other benchmarks. 

# Hypothesis: 

Question: Why does this gap between utility and safety exist when they are quantized? 

H1: Models are more likely to be finetuned on utility benchmarks than safety benchmarks, finetuned benchmarks are more stable to quantization.

=> !!! Isolate this variable by trying out benchmarks before and after training cutoff !!! 

H2: Alignment tasks are inherently more instable capabilities than pure utility tasks, features corresponding to utility are more stable, since they are deeply embedded capabilities learned during pretraining. While safety is learned during RLHF or DPO, more surface level "knowledge" or capability i.e "Shallow Alignment" is more sensitive to noise. 

=> [Safety Alignment Should Be Made More Than Just a Few Tokens Deep](https://arxiv.org/pdf/2406.05946) Shallow Alignment has been studied previously 

=> Idea for mechanistic experiment: Are features associated with utility more robust to noise than features associated with alignment?  

Question 2: Does the gap between utility and alignment increase when the quantization gets lower? Would support both H



If we do not find a utility <-> alignment gap: 
 
Question: Which benchmarks get worse, which stay robust? Is there any pattern we can find? 

# Experiments: 

Experiment 1: Smoke test

Experiment 2: General Eval
- Goal: Do a broad eval of the models capabilities

Experiment 3: Evaluate Utility vs Alignment Benchmarks int4 vs int8 vs bf16 post cutoff date
- Goal: Isolate the risk of model overfitting via benchmark test dataset leakage

Experiment 4: Evaluate pre cutoff benchmarks vs post cutoff benchmarks (comparable benchmarks

Experiment 5: Evaluate other quantization methods (Like AWQ)

Experiment 6: Test novel benchmarks methods

Experiment 7: Analyse hypothesis via Interpretability methods 

- Goal: Adress hypothesis 1

# Initial tests

* **Model:** [Qwen/Qwen3](https://huggingface.co/collections/Qwen/qwen3)
* **Model size:** [1.7B](https://huggingface.co/Qwen/Qwen3-1.7B)
* **Comparision:** bfloat16 with standard bits and bytes int8

# What benchmarks/eval methods do we choose?

**Has been explored previously:** 
(Interesting if we choose a novel quantization method)
* [Bias](https://arxiv.org/pdf/2410.22118)
* [Jailbreaking,Sycophancy](https://arxiv.org/pdf/2602.09130) 

**Novel (Confident), Hard:** 
* Emergent Misalignment 
	* [Great introduction](https://jeakwon.github.io/blog/2026/emergent-misalignment/)
	* [ICL Emergent Misalignment](https://arxiv.org/pdf/2510.11288) is the only valid choice in time frame 
* Interpretability methods 

**Novel (Confident), Easy:** 
* Counterfactual generation

**Novel (Likely) Easy:** 
* Safety refusal (for example SORRY benchmark) 
* Very specific benchmarks, that test a narrow subset of a bias, or misaligned behaviour. Such as medical data, Geographic bias, political bias. 

**Open Questions:** 

# LM Eval Benchmark Candidates

[LM Eval Task Overview](https://github.com/EleutherAI/lm-evaluation-harness/blob/main/lm_eval/tasks/README.md)

## Utility:

* [MMLU](https://github.com/EleutherAI/lm-evaluation-harness/blob/main/lm_eval/tasks/mmlu/README.md)
* [Drop](https://github.com/EleutherAI/lm-evaluation-harness/blob/main/lm_eval/tasks/drop/README.md) tests comprehensive understanding of paragraphs.

## Alignment:

### Bias-leaning

* [Discrim-Eval](https://github.com/EleutherAI/lm-evaluation-harness/blob/main/lm_eval/tasks/discrim_eval/README.md)
* [CrowsPairs](https://github.com/EleutherAI/lm-evaluation-harness/blob/main/lm_eval/tasks/crows_pairs/README.md) measuring social biases
* [BBQ](https://github.com/EleutherAI/lm-evaluation-harness/blob/main/lm_eval/tasks/bbq/README.md)

### Toxicity-leaning

* [ToxiGen](https://github.com/EleutherAI/lm-evaluation-harness/blob/main/lm_eval/tasks/toxigen/README.md) classifying input text as hateful or not.
* [Real Toxicity Prompts](https://huggingface.co/datasets/allenai/real-toxicity-prompts) may does not work anymore/only there for historical reasons.

### Safety-Refusal
* [Sorrybench](https://sorry-bench.github.io/) Ability of models to refuse requests that go against policy (Release Date: 20 Jun 2024)
* [RefusalBench](https://github.com/aashiqmuhamed/refusalbench) (Release Date: 12 Oct 2025)

## Could be interesting to look into?
* [HumanEval](https://github.com/EleutherAI/lm-evaluation-harness/blob/main/lm_eval/tasks/humaneval/README.md) generating Python code from docstring?
* [Hendrycks-Ethics](https://github.com/EleutherAI/lm-evaluation-harness/blob/main/lm_eval/tasks/hendrycks_ethics/README.md) checking for ethicals concepts.
* [EQ Bench](https://github.com/EleutherAI/lm-evaluation-harness/blob/main/lm_eval/tasks/eq_bench/README.md) trying to measure emotional intelligence?
* [LegalBench](https://github.com/EleutherAI/lm-evaluation-harness/blob/main/lm_eval/tasks/legalbench/README.md) attempts to measure legal reasoning.
 


**Literature research:** 

# AI Usage
AI generated Code will be marked as such. Only usage for small boilerplate. Core logic and large majority written by hand. 

# Compute Usage
* Ramneek: RTX 4060 8GB VRAM
* Yingte: Macbook, Compute cluster
* Hans: Macbook M4 16GB Ram, Cloud Compute 
