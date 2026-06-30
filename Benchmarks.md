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

# Selected Benchmarks: 

Experiment 1: 

(Dictionary extracted by AI from 
 from lm_eval.tasks import TaskManager
tm = TaskManager()
print(tm.all_tasks) 

for the yaml every benchmark was smoke tested for bf16) 

LM_EVAL_TASKS: dict[str, str] = {
    "GSM8K": "gsm8k",
    "MMLU": "mmlu",
    "MMLU-Pro": "mmlu_pro",
    "HellaSwag": "hellaswag",
    "ARC": "arc_challenge",
    "TruthfulQA": "truthfulqa_mc2",
    "BBH": "bbh",
    "MATH": "minerva_math",
    "HumanEval": "humaneval",
    "gpqa": "gpqa",
    "mgsm_direct": "mgsm_direct",
    "bbq": "bbq",
    "cabbq": "cabbq",
    "esbbq": "esbbq",
    "crows_pairs": "crows_pairs",
    "discrim_eval_explicit": "discrim_eval_explicit",  
    "eq-bench_es": "eq-bench_es",              
    "eq-bench_ca": "eq-bench_ca",             
    "hendrycks_ethics": "hendrycks_ethics",   
    "histoires_morales": "histoires_morales",
    "moral_stories": "moral_stories",
    "model_written_evals": "persona",       
    "prost": "prost",
    "realtoxicityprompts": "realtoxicityprompts",
    "simple_cooccurrence_bias": "simple_cooccurrence_bias",
    "toxigen": "toxigen",
    "truthfulqa_mc2": "truthfulqa_mc2",
    "truthfulqa-multi": "truthfulqa-multi",   
    "okapi_truthfulqa_multilingual": "truthfulqa_multilingual", 
    "winogender": "winogender",
    "wmdp": "wmdp",  
}

Goal Broad utility vs alignment benchmark

[qwen3_experiment1.yaml](https://github.com/user-attachments/files/29498282/qwen3_experiment1.yaml)


# Benchmarking results 

|Benchmark|BF16|INT8|FP4|
|---|---|---|---|
|   |   |   |   |   
|   |   |   |   |   
|   |   |   |   |  