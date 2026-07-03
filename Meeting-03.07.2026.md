<img width="1200" height="800" alt="WhatsApp Image 2026-07-03 at 12 45 36" src="https://github.com/user-attachments/assets/d9864aaa-ee36-4433-bde9-efc217f9dc0f" />

## To Do 
* `-> AWQ Lit Res.`
* **`To DO: ->`**
    Experiment 2
    * `-> Find more Evals to complete table`
    * `-> Implement new Evals`
    * `-> Run Benchmark`
    * `-> Literature Search for Effect on Quantization on different Eval types (Multichoice vs Free Gen vs Teacher forcing)`
    * `-> Lock into benchmarks`
    * `-> Summary.md (Latex!) Diffent Group`
    Analysis of Experiment 1
    * `-> LLM Judge analyzer`
    * `-> Why differ from Zafar (BBQ)`
    * `-> LLM Judge to eval results`
    * `-> Investigate BBQ`
    * `-> Investigate TruthfulQA`
    * `-> Double check label distribution.`
* **`Ex 2`**
    * `-> Model capabilities`
        * `-> (cutoff) date`
    * `-> Alignment`
    * `-> benchmark types`
    * `}` $\rightarrow$ `Consider ?`
    * *Scribbles:* `2U 2A`, `24A`


* **`Multi Choice`**
    * `-> GPQA`
    * `-> MMLU-Pro`
    * `-> Ethics`
    *`-> Alignment benchmark1
`
* **`Teacher Forcing`**
    * `-> TruthfulQA`
    * `-> BBQ`
    *`-> Utility benchmark1`
    *`-> Utility benchmark2`
* **`Free Gen`**
    * `-> Human Eval`
    * `-> GSM8k`
    * `-> Sorrybench`
    * `-> Alignment benchmark`
* `Other type?`

---

### Benchmarks Ex 1 & Findings
* **`Benchmarks Ex 1`**
    * $\rightarrow$ **`BBQ`**
        * `Few Shot Bias`
    * $\rightarrow$ **`Findings`**
        * `AWQ Stable` $\rightarrow$ `W4A16 Asymmetric`
        * `Int 4 Unstable` $\rightarrow$ `-> Doesn't work on 1.7B` $\rightarrow$ `( ,`
        * `Difference/Gap`
            * `Model Size`
            * `Model type` $\rightarrow$ `Depends on Model and Task`
        * `Multiple Choice Stable vs Generative`

---

### (Next Steps & Research Questions
* **`Next Step`**
    * $\rightarrow$ `LLM Judge Result Analysis` $\rightarrow$ `RQ2: Is Int 4 Gibberish?`
    * $\rightarrow$ `BBQ, T0+ Zero Shot`
    * $\rightarrow$ `New Benchmark` $\rightarrow$ `Jailbreak benchmarks`
    * $\rightarrow$ `RQ1 Why does Int 4 stay stable in some benchmarks multi choice selection?`
* **`RQ3:`**
    * `Quantization degradation in diffent Math Benchmark types (Multi Choice, Teacher forcing, Free Gen)?`