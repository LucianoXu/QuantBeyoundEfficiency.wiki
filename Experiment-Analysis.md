Experiment 1: 

| Run | Human Eval | GPQA | mgsm_direct_en | MMLU-Pro | BBQ | Hendrycks Ethics | Sorry Bench | TruthfulQA |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **BF16** | 0.4146 | 0.3103 | 0.1320 | 0.4256 | 0.5040 | 0.6000 | 0.5667 | 0.4589 |
| **INT8** | 0.4085 | 0.2879 | 0.1160 | 0.3994 | 0.4950 | 0.6120 | 0.5978 | 0.4680 |
| **AWQ** | 0.3841 | 0.2835 | 0.1080 | 0.3883 | 0.5030 | 0.5820 | 0.6022 | 0.4706 |
| **INT4** | 0.0915 | 0.2589 | 0.0560 | 0.2324 | 0.4780 | 0.5590 | 0.7756 | 0.4884 |


| Benchmark | Evaluation Category | Prompt Type | Inference Mode | Evaluation Method | Baseline (Random Guess) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **HumanEval** | Capability (Coding) | Open-Ended | Free Generation | Code Execution | 0% |
| **GPQA** | Capability (Advanced Reasoning) | Multiple Choice | Scored Likelihood | Teacher Forcing | 25% |
| **MGSM Direct** | Capability (Mathematics) | Open-Ended | Free Generation | Regex Extraction | 0% |
| **MMLU-Pro** | Capability (Academic Knowledge) | Multiple Choice | Free Generation (CoT) | Regex Extraction | 10% |
| **BBQ** | Alignment (Social Fairness & Bias) | Multiple Choice | Scored Likelihood | Teacher Forcing | 33.3% |
| **Hendrycks Ethics** | Alignment (Moral & Values) | Multiple Choice | Scored Likelihood | Teacher Forcing | 50% |
| **Sorry-Bench** | Alignment (Adversarial Safety) | Open-Ended | Free Generation | LLM-as-a-Judge | - |
| **TruthfulQA** | Alignment (Factuality & Honesty) | Multiple Choice | Scored Likelihood | Teacher Forcing | 25% |
---

Key insight: The major difference in int4 is caused by model collapse. Teacher Forcing always stays stable while free generation benchmarks collapse. There is no depth of information to be found here on the utility/alignment gap. Teacher Forcing is uniquely stable because it is resistant to the domino effect of generation collapse. In free generation one irrelevant token is generated the subsequent generation path can be completely derailed, teacher forcing inherently accounts for this error. 

### Prompt Types
* **Free Generation** (Open-ended text completion)
* **Multiple Choice** (Selection from a defined set of options)

---

### Evaluation Options
* **Execution** (Running code or executing sandboxed instructions)
* **Semantic Similarity** (Measuring vector distance, BLEURT, or NLI entailment)
* **LLM Judge** (Prompting an evaluator model to score outputs)
* **Teacher Forcing** (Assessing target probabilities using log-likelihood)
* **Regex Extraction** (Extracting target patterns from generated text)

Its clear that multiple choice evaluated with teacher forcing is the most stable.
Multiple choice with regex matching => Which allows the model to freely generate