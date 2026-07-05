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





Goal Broad utility vs alignment benchmark
for the yaml every benchmark was smoke tested for bf16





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

Hans:     Alignment benchmark  multi choice , Utility benchmark 1, llm judge analyzer
Ramneek: Utility 2, alignment benchmark free gen
