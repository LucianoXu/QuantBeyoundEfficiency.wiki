<img width="1200" height="800" alt="WhatsApp Image 2026-07-03 at 12 45 36" src="https://github.com/user-attachments/assets/d9864aaa-ee36-4433-bde9-efc217f9dc0f" />

- **To Do**
  - AWQ Literature Research
  - Experiment 2
    - Find more Evals to complete table
    - Implement new Evals
    - Run Benchmark
    - Literature Search for Effect of Quantization on different Eval types (Multichoice vs Free Gen vs Teacher forcing)

  - Analysis of Experiment 1
    - LLM Judge analyzer
    - Investigate why results differ from Zafar (AWQ)
    - Use LLM Judge to evaluate results
    - Investigate BBQ
    - Investigate TruthfulQA
    - Double check label distribution in lmeval and define the random baseline for each benchmark (important for report) 
   
  - Report 
   - Start writing LaTeX (Different Branch)

- **Experiment 2**
  - Optimally find 2 Utility and 2 alignment benches, that are very similar, for example for Multi-Choice each option should have the same amount of choices and the same random baseline

  - Multi Choice
    - GPQA
    - MMLU-Pro
    - Ethics
    - Alignment benchmark 1

  - Teacher Forcing
    - TruthfulQA
    - BBQ
    - Utility benchmark 1
    - Utility benchmark 2
  - Free Gen
    - Human Eval
    - GSM8k
    - Sorrybench
    - Alignment benchmark
  - Other types

- **Benchmarks Experiment 1 and Findings**
  - Benchmarks Experiment 1
    - BBQ (Few Shot Bias)
  - Findings
    - AWQ is stable (W4A16 Asymmetric)
    - Int 4 is unstable (does not work on 1.7B model)
    - Performance gap depends on model size and model type (varies by model and task)
    - Multiple choice is stable compared to generative tasks

- **Next Steps and Research Questions**
  - Next Steps
    - LLM Judge Result Analysis (RQ2: Is Int 4 Gibberish?)
    - BBQ, T0+ Zero Shot
    - New Benchmark (Jailbreak benchmarks)
    - RQ1: Why does Int 4 stay stable in some multiple choice selection benchmarks?
  - RQ3: Quantization degradation in different Math Benchmark types (Multi Choice, Teacher forcing, Free Gen)?