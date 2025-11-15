LLM Experimentation: Text Generation with GPT-2

Michael Tamirat
Model Used: GPT-2 (Hugging Face)  
Task: Text Generation


Project Description

The project that I created demonstrates text generation using the Hugging Face GPT-2 model.  
A single prompt is used, and the output is generated under three different temperature settings:

- Temperature controls randomness and creativity in text generation.
- Lower temperature = more predictable  
- Higher temperature = more creative and chaotic

Model/Library Details:
- Hugging Face Transformers  
- Model: gpt2 
- Backend: PyTorch

| Temperature | Output Snippet                                                                      | Observation                                                     |
| ----------- | ----------------------------------------------------------------------------------- | --------------------------------------------------------------- |
| 0.2     | “The structure was part of an ancient system designed for scientific study...”      | Very deterministic, factual, stable output. Minimal creativity. |
| 0.7     | “It shimmered faintly, reacting to their presence as if awakening...”               | Balanced creativity and coherence. Good storytelling.           |
| 1.0    | “The metal hummed like a living dream as explorers argued whether it was a portal…” | Highly creative, unpredictable, sometimes chaotic.              |
