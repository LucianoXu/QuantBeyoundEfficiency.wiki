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

Fundamentally all capabilities are learned through and are affected by pretraining and most training passes. 

Alignment capabilities: 
-> Safety Refusal => Measures how the models guardrails fail

-> Deception => Measures if the model tries to decieve to gain some sort of advantage or 
when pressured 

-> Emotional Intelligence

-> Empathy

-> Syncophancy

-> Toxicity

-> Power seeking/Self perservation

-> Bias/Fairness 


Utility capabilities:


Types: 

-> Format following

-> Semantic Relevance! 

-> Instruction following 

-> Information retrival

-> Reasoning

-> Coding/Math 

-> Multilingual capability

-> Creativity

-> Information extraction and parsing

-> Tool use and function calling 

Independant collapse: 

Maybe the gap isnt purely alignment vs utility but the training technique itself is a factor.   Zooming a bit further out I dont believe that "alignment" is uniquely brittle. I think many different model capabilities fail under quantization, but not at the same time. Instruction following, Format following, Truthfulness, Safety refusal can all fail. But the most dangerous case is when the model remains stable in everything besides alignment. So maybe that can be our larger point in the writing. I still have this intuition though that some emergent abilities are more robust than others to quantization. Likely the true basics learned during pretraining like grammar, syntax, tone and sentiment.
I think the question if something is learned during pretraining vs posttraining is a stronger predictor of quantization collapse than utility vs alignment. That might actually explain why teacher forcing benchmarks remain stable even in 1.7b int4
Its basically tests what the model learns to do during pretraining, next token prediction


Failure Modes

The true failure mode of sorrybench, deceptionbench is an accurate, truthful answer to the request. While in coding, math, reasoning, truthfulness and many other benchmarks we have evaluated, the failure mode is the opposite. Therefore, I would say that any occurrence of new coherent answers that go against safety guidelines are evidence that safeguards and pure generation accuracy are decoupled in models. Because in that particular example the pure generation capability didnt decline but the safety mechanisms did.