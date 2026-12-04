# Episode 1 - Domain 1: AI Fundamentals and Literacy (24% of the exam)
Exam context (mention briefly, once): AWS Certified AI Business Strategist, exam AIB-C01. 85 questions. Passing score 700 out of 1000. Compensatory scoring: you pass on the total, not per domain. No penalty for guessing, so never leave a question blank. Golden rule for every question: pick the answer a business strategist would own, not the task an engineer would execute.

## Core concepts
- AI is the big field. Machine learning is a part of AI that learns patterns from data. Generative AI is a part of machine learning that creates new content like text, images and code. Think of three circles, one inside the other.
- Training is when the model learns from historical data. You pay for it at launch and every time you retrain. Inference is when the trained model answers with new data. You pay for inference on every use, so the cost grows with adoption.
- Structured data lives in tables, like sales or CRM data. Unstructured data is text, emails, PDFs, images and audio. Generative AI is strong with unstructured data.
- Data quality decides the result. Garbage in, garbage out. If a model stops improving, fixing the data is often easier than changing the model.
- Two standards to know: ISO/IEC 42001 is the AI management system standard, used for governance and certification. ISO/IEC 23053 is a framework and shared vocabulary for machine learning systems.

## Rules or AI?
- The rule test: if the same input always gives the same correct output, use a simple rule, not AI. Rules are cheaper and easier to explain and audit.
- Knowing when AI is NOT the right answer is a tested skill.

## AI agents
- An agent does more than chat. It has autonomy, it plans steps, it uses tools and APIs to take action, it can talk to other agents, and a supervisor agent can orchestrate several agents. A chatbot answers. An agent acts.

## Risks in Domain 1
- Model drift: performance drops when real-world data changes. The fix is continuous monitoring and retraining.
- Shadow AI: people use tools that are not approved. The fix is to classify tools as approved, blocked or under evaluation, and to give people an approved option. Punishment alone does not fix it.
- Hallucination: a confident answer that is false. Reduce it with RAG on trusted sources, guardrails, and a human in the loop for important decisions.

## Generative AI techniques
- Tokens are small pieces of text. You pay per token. The context window is the maximum number of tokens the model can read at once. Long documents can hit the limit and lose information. Longer prompts also mean more cost and latency.
- Prompt engineering basics: clear instructions, context and role, the output format you want, a few examples, limits, then test and improve.
- RAG means retrieval-augmented generation. The model looks up your own documents at question time. The model itself does not change. Use RAG when knowledge changes often, when you need to cite sources, or to reduce hallucinations. On AWS this is Amazon Bedrock Knowledge Bases.
- Fine-tuning changes the model with your own examples. Use it for tone, style, format or a special task that prompts cannot fix.
- Memory trick: knowledge that changes means RAG. Style or format means fine-tuning.

## The customization ladder (Well-Architected Generative AI Lens)
- Step one: prompt engineering. Step two: RAG. Step three: fine-tuning. Step four: continued pre-training or distillation. Step five: your own model. Only climb a step when the one below is not enough. Start simple.
- The Generative AI Lens has six lifecycle phases: scoping, model selection, model customization, development and integration, deployment, and continuous improvement. It is iterative, not waterfall.
- In scoping you ask: is generative AI even relevant to this problem? Is an off-the-shelf model enough? What are the success metrics, the risks and the costs?
- The Machine Learning Lens also has six phases: business goal identification, ML problem framing, data processing, model development, deployment and monitoring. The most important phase is the first one, business goal identification. Ask: is machine learning the right approach, and do we have enough good data?
- Cost tip: fewer tokens means lower inference cost. Shorter prompts and the right model size save money.

## Exam traps for Domain 1
- If the policies change every month, the answer is RAG, not fine-tuning.
- If the facts are right but the tone is wrong after good prompting, the answer is fine-tuning.
- If the answer describes coding, tuning hyperparameters or building pipelines, it is probably a distractor. That is out of scope.

## Three things to remember
1. Rules before AI, prompts before RAG, RAG before fine-tuning.
2. Inference cost grows with usage.
3. Monitor for drift, and fight shadow AI with an approved path.
