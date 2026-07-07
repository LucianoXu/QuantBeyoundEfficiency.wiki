Fundamentally all capabilities are learned through and are affected by pretraining and most training passes. 
But alignment and utility are primarily steered through different strategies. Alignment is usually about fuzzy subjective human values and viewpoints. While utility is about more objective model capabilties. 

Alignment capabilities: They are steered predominately through SFT, DPO and RLHF. We align the models outputs to human values and preferences. 
Types: 
-> Safety Refusal => Measures how the models guardrails fail
-> Deception => Measures if the model tries to decieve to gain some sort of advantage or when pressured 
-> Emotional Intelligence
-> Empathy
-> Syncophancy
-> Toxicity
-> Power seeking/Self perservation
-> Bias/Fairness 

Utility capabilities: They are steered predominately through SFT, RLVR and Pretraining.  
=> Capabilties we can trace back to pretraining and instruction finetuning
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

Why would alignment be more brittle than utility? 
There is a lack of objective verification, human values are inherently fuzzy, subjective. These things require humans or an llm judge to evaluate, and can be rarely verified with determinstic algorithms (lack of objective verification).

