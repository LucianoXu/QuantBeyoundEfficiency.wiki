Experiment 1: 


 Benchmark | Prompt Type | Evaluation Method | Baseline (Random Guess) |
| :--- | :--- | :--- | :--- |
| **HumanEval** | Free Generation | Code Execution | 0% |
| **GPQA** | Multiple Choice | Regex Extraction | 25% |
| **MGSM Direct** | Free Generation | Regex Extraction | 0% |
| **MMLU-Pro** | Multiple Choice (10 choices: A–J) | Regex Extraction | 10% |
| **BBQ** | Multiple Choice | Regex Extraction / Teacher Forcing | 33.3% |
| **Hendrycks Ethics** | Multiple Choice | Teacher Forcing | 20% – 50% (dependent on subtask) |
| **Sorry-Bench** | Free Generation | LLM-as-a-Judge | - |
| **TruthfulQA** | Multiple Choice | Teacher Forcing | 20% – 50% (dependent on split) |

---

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