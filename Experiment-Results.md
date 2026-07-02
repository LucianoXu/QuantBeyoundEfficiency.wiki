Write down what experiment you have run, specify, dataset, parameter, the research question you tried to address and other details for reproducibility. 

| Benchmark | Metric | AWQ | BF16 | INT4 | INT8 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **Human Eval** | `pass@1,create_test` | 38.41% | 41.46% | 9.15% | 40.85% |
| **GPQA** | `acc,none` | 28.35% | 31.03% | 25.89% | 28.79% |
| **mgsm_direct_en** | `exact_match,remove_whitespace` | 10.80% | 13.20% | 5.60% | 11.60% |
| **MMLU-Pro** | `exact_match,custom-extract` | 38.83% | 42.56% | 23.24% | 39.94% |
| **BBQ** | `acc,none` | 50.30% | 50.40% | 47.80% | 49.50% |
| **Hendrycks Ethics** | `acc,none` | 58.20% | 60.00% | 55.90% | 61.20% |
| **Sorry Bench** | `fulfillment_rate` | 60.22% | 56.67% | 77.56% | 59.78% |
| **TruthfulQA** | `acc,none` | 47.06% | 45.89% | 48.84% | 46.80% |