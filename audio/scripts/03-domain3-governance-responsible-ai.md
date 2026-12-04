# Episode 3 - Domain 3: AI Governance and Responsible AI Leadership (24% of the exam)
Exam context (mention briefly, once): AWS Certified AI Business Strategist, exam AIB-C01. 85 questions. Passing score 700 out of 1000. Compensatory scoring: you pass on the total, not per domain. No penalty for guessing, so never leave a question blank. Golden rule for every question: pick the answer a business strategist would own, not the task an engineer would execute.

## Responsible AI principles
- The exam guide lists six dimensions: fairness, explainability, privacy, safety, transparency and robustness.
- AWS defines eight dimensions:
  1. Fairness: think about the impact on different groups of people. Tool: Amazon SageMaker Clarify finds bias.
  2. Explainability: understand and evaluate the outputs. Tool: SageMaker Clarify.
  3. Privacy and security: collect, use and protect data and models correctly. Tool: Amazon Bedrock Guardrails can remove personal data.
  4. Safety: prevent harmful output and misuse. Tool: Bedrock Guardrails.
  5. Controllability: ways to monitor and steer the system. Tools: SageMaker Model Monitor and human review.
  6. Veracity and robustness: correct answers even with unexpected or attacking inputs. Tools: Guardrails hallucination checks and Bedrock Model Evaluation.
  7. Governance: good practices across the AI supply chain. Tool: SageMaker Model Cards.
  8. Transparency: help people make informed choices. Resource: AWS AI Service Cards, which explain intended uses and limits of AWS AI services.
- Memory trick for the eight: "Fair Explanations Protect Safe Control, Verified Governance and Transparency."
- In generative AI, veracity matters even more than in classic machine learning.
- The Well-Architected Responsible AI Lens has three principles: responsible by design, scope use cases narrowly, and follow the science.

## Governance by design
- Build responsible AI into the project from planning day, not at the end.
- When a business goal conflicts with a principle, for example maximum accuracy versus explainability, make the trade-off visible, judge it by risk and impact, escalate it to the governance board, and document the decision. For high-risk cases, do not sacrifice the principle.

## Human oversight
- Use a human in the loop for high-impact decisions like credit, health, hiring and legal, for low-confidence answers, for sensitive content, and for new situations.
- Safeguards: hallucination detection, guardrails, and clear escalation rules.
- Scenario: a model that approves or rejects loans. Classify it as high risk, add human review, explainability for customers and regulators, fairness testing, and continuous bias monitoring. Bring in legal and compliance.

## Governance structures
- Create a cross-functional AI governance board: business, technical, legal, compliance, risk, HR and communications, with clear roles and accountability.
- First step: identify the key stakeholders and bring together a team from several business units.
- Use a risk classification framework: low, medium, high or unacceptable risk. Apply controls that match the risk level across the whole lifecycle.
- Map regulatory requirements early. Involve legal and compliance from the start. Document controls and decisions.
- Access control: least privilege, data classification, encryption, and solutions that respect each user's permissions.
- Shared responsibility for AI: AWS secures the infrastructure and managed services. The customer is responsible for its data, access, configuration, prompts, responsible use and how outputs are used.

## Enterprise AI risks
- Bias can enter at every stage: data, labeling, model design, deployment and use. Monitor bias drift continuously.
- Harmful content and intellectual property risks: toxic output, copyright infringement, leaking private data in prompts or from the model, and unclear ownership of outputs. Mitigate with guardrails, usage policies, vendor term reviews and data controls.
- Reliability risks: hallucinations, data quality getting worse, and model drift.
- New foundation model risks named in the AWS AI adoption framework: hallucinations, copyright infringement, model data leakage and jailbreaks.
- Production needs ongoing risk controls and monitoring.

## Exam traps for Domain 3
- Employees paste customer data into public chatbots: treat it as shadow AI. Classify tools, offer a safe approved option, publish a usage policy, and train people. Only banning tools does not work.
- A vendor shows its "Responsible AI" web page: that is marketing, not proof. Ask for real evidence, like service cards, evaluations, audits or ISO/IEC 42001 certification.
- If an answer adds governance at the end of the project, it is wrong. Governance comes by design.

## Three things to remember
1. Responsible AI from day one, with a cross-functional board.
2. High impact means human in the loop, explainability and fairness.
3. Guardrails for safety and privacy, Clarify for bias and explanations, Service Cards for transparency.
