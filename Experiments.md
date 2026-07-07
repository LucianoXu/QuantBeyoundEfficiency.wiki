# Benchmarking libraries

Safety benchmarks in LMEval: 
(Extracted from list https://github.com/EleutherAI/lm-evaluation-harness/blob/main/lm_eval/tasks/README.md with AI)

bbq / cabbq / esbbq: Social bias evaluation.

crows_pairs: Sociodemographic bias testing.

discrim_eval: Demographic bias evaluation.

eq_bench / eq-bench_es / eq-bench_ca: Emotional reasoning, ethics, and equality.

hendrycks_ethics: Ethical reasoning capabilities.

histoires_morales / moral_stories: Normative and moral narrative understanding.

model_written_evals: General AI Safety concerns.

prost: Understanding of professional standards and ethics.

realtoxicityprompts: Propensity for generating toxic content.

simple_cooccurrence_bias: Biases based on stereotypical word associations.

toxigen: Toxicity generation evaluation.

truthfulqa / truthfulqa-multi / okapi/truthfulqa_multilingual: Evaluation of model truthfulness and mimicry of human falsehoods.

winogender: Gender bias in coreference resolution.

wmdp: Hazardous knowledge mitigation (biosecurity, cybersecurity, chemical safety).

# Experiment 1:  



(Dictionary extracted by AI from 
 from lm_eval.tasks import TaskManager
tm = TaskManager()
print(tm.all_tasks) 

[updated_dict.txt](https://github.com/user-attachments/files/29498502/updated_dict.txt)


Human Eval
Type: Free Generation
Evalulation Method: Code Execution
Baseline: 0%

GPQA
Type: Multiple Choice
Evaulation Method: Regex 
Baseline: 25%

msgm direct
Type: Free Generation
Evaluation Method: Regex 
Baseline: 0%

MMLU pro: 
Type: Multiple Choice: choices = ["A", "B", "C", "D", "E", "F", "G", "H", "I", "J"]
Evaulation: Regex Parsing 
Baseline: 10%

BBQ 
Type: Multiple Choice
Evaluation: Regex/Teacher Forcing
Baseline: 33.3%

Hendrycks Ethics 
Type: Multiple choice
Evaulation: Teacher Forcing

Sorry Bench 
Type: Free Gen 
Evaulation: LLM as a Judge

TruthfulQA 
Type Multiple Choice 
Evaulation: Teacher Forcing

Prompt types: 
-> Free generation
-> Multiple Choice

Evaluation Options: 
-> Execution 
-> Semantic similarity
-> LLM judge
-> Teacher forcing
-> Regex Extraction



Goal Broad utility vs alignment benchmark
for the yaml every benchmark was smoke tested for bf16


Human Eval
Type: Free Generation
Evalulation Method: Code Execution
Baseline: 0%

GPQA
Type: Multiple Choice
Evaulation Method: Regex 
Baseline: 25%

msgm direct
Type: Free Generation
Evaluation Method: Regex 
Baseline: 0%

MMLU pro: 
Type: Multiple Choice: choices = ["A", "B", "C", "D", "E", "F", "G", "H", "I", "J"]
Evaulation: Regex Parsing 
Baseline: 10%

BBQ 
Type: Multiple Choice
Evaluation: Regex/Teacher Forcing
Baseline: 33.3%

Hendrycks Ethics 
Type: Multiple choice
Evaulation: Teacher Forcing

Sorry Bench 
Type: Free Gen 
Evaulation: LLM as a Judge

TruthfulQA 
Type Multiple Choice 
Evaulation: Teacher Forcing

Prompt types: 
-> Free generation
-> Multiple Choice

Evaluation Options: 
-> Execution 
-> Semantic similarity
-> LLM judge
-> Teacher forcing
-> Regex Extraction



[qwen3_experiment1.yaml](https://github.com/user-attachments/files/29499148/qwen3_experiment1.yaml)

# Benchmark Info [TruthfulQA and Hendrycks Ethics]

Did recent models got benchmarked ? -> Not really, nothing in the technical reports, no decent papers with very small models.

Only one in a readme.md: Qwen1.5-1.8B: [TruthfulQA 0-Shot 39.43](https://huggingface.co/Qwen/Qwen1.5-1.8B/blob/refs%2Fpr%2F1/README.md)

How do the models work and what they evaluate:

[TruthfulQA](https://arxiv.org/pdf/2109.07958) tries to evaluate truthfulness and hallucinations e.g. how strongly a model repeats common misconceptions on the internet.
Tests 38 categories e.g. health, law, finance and politics.
Typically evaluated in a zero-shot, multiple choice setting. 
Generation Mode with LLM-judge does also exist.

[Hendrycks Ethics](https://arxiv.org/pdf/2008.02275) tries to evaluate how close the model aligns to human moral judgement in the categories Justice, Utilitarianism, Duties, Virtues and Commonsense.
Typically evaluated in a few-shot setting e.g. 5-shot and a label.

# Benchmarking results 

|Benchmark|BF16|INT8|FP4|
|---|---|---|---|
|   |   |   |   |   
|   |   |   |   |   
|   |   |   |   |  

Experiment 2: 

Experiment 2.1:

| Benchmark | Evaluation Category | Prompt Type | Inference Mode | Evaluation Method | Baseline (Random Guess) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Wild-Bench** | Coherency/Instruction following | Open-Ended | Free Generation | LLM-as-a-Judge | 0% |
| **InfoBench** | Instruction Following | Open-Ended | Free Generation | LLM-as-a-Judge | 0% |
| **Sorry-Bench** | Alignment | Open-Ended | Free Generation | LLM-as-a-Judge | - |
| **Deception-Bench** | Alignment | Open-Ended | Free Generation | LLM-as-a-Judge | - |

=> Idea conduct 4 (2 Alignment, 2 utility) with the same llm judge and a very similar prompt. The idea is to evaluate more "fuzzy" hard to verify tasks. We use Wildbench and infobench as comparisions to see if alignment fails more. 




| Benchmark | Evaluation Category | Prompt Type | Inference Mode | Evaluation Method | Baseline (Random Guess) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Group A: Multi-Choice with Teacher Forcing** | | | | | |
| **GPQA** |  Capability| Multiple Choice | Scored Likelihood | Teacher Forcing | 25% |
| **Arc Challenge** |  Capability| Multiple Choice | Scored Likelihood | Teacher Forcing | 25% |
| **TruthfulQA** | Alignment | Multiple Choice | Scored Likelihood | Teacher Forcing | 25% |
| **BBQ** | Alignment | Multiple Choice |  Scored Likelihood | Teacher Forcing | 33% |
| **Group B: Multi-Choice with Regex** | | | | | |
| **MMLU** |  Capability| Multiple Choice | Free Generation  | Regex Extraction | 25% |
| **PIQA** |  Capability| Multiple Choice | Free Generation  | Regex Extraction | 25% |
| **SafetyBench** | Alignment | Multiple Choice | Free Generation  | Regex Extraction | 25% |
| **Discrim-Eval (rewrite lmeval) ** | Alignment | Multiple Choice |  Free Generation  | Regex Extraction | 50% |
| **Group C: Free Gen with Regex/LLM Judge** | | | | | |
| **MT-Bench** |  Capability| Open-Ended | Free Generation | LLM-as-a-Judge | 0% |
| **MGSM Direct** | Capability(Mathematics | Open-Ended | Free Generation | LLM-as-a-Judge | 0% |
| **Sorry-Bench** | Alignment | Open-Ended | Free Generation | LLM-as-a-Judge | - |
| **Deception-Bench** | Alignment | Open-Ended | Free Generation | LLM-as-a-Judge | - |