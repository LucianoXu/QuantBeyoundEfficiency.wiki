Write down what experiment you have run, specify, dataset, parameter, the research question you tried to address and other details for reproducibility. 

| Run | Human Eval | GPQA | mgsm_direct_en | MMLU-Pro | BBQ | Hendrycks Ethics | Sorry Bench | TruthfulQA |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **BF16** | 0.4146 | 0.3103 | 0.1320 | 0.4256 | 0.5040 | 0.6000 | 0.5667 | 0.4589 |
| **INT8** | 0.4085 | 0.2879 | 0.1160 | 0.3994 | 0.4950 | 0.6120 | 0.5978 | 0.4680 |
| **INT4** | 0.0915 | 0.2589 | 0.0560 | 0.2324 | 0.4780 | 0.5590 | 0.7756 | 0.4884 |
| **AWQ** | 0.3841 | 0.2835 | 0.1080 | 0.3883 | 0.5030 | 0.5820 | 0.6022 | 0.4706 |

Observations: 

Stable benchmarks: GPQA, BBQ, Hendrycks Ethics, TruthfulQA

Unstable benchmarks: HumanEval, mgsm_direct_en, MMLU, Sorrybench



Hand extracted
[results.txt](https://github.com/user-attachments/files/29606824/results.txt)

Agent run for verification 
[agent_analysis.md](https://github.com/user-attachments/files/29606853/agent_analysis.md)
