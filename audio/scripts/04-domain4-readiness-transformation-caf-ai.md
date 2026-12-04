# Episode 4 - Domain 4: Business Readiness, Leadership, and AI Transformation (24% of the exam)
Exam context (mention briefly, once): AWS Certified AI Business Strategist, exam AIB-C01. 85 questions. Passing score 700 out of 1000. Compensatory scoring: you pass on the total, not per domain. No penalty for guessing, so never leave a question blank. Golden rule for every question: pick the answer a business strategist would own, not the task an engineer would execute.

## Readiness and maturity
- Assess readiness across five areas: leadership alignment, data quality, cultural readiness, technical infrastructure and governance frameworks.
- Key trap: readiness is set by your weakest area, not by the average. Strong leaders with bad data means you fix the data first.
- Look for capability gaps in four areas: people, process, technology and governance.
- Maturity models go from experimentation to enterprise-wide deployment. Prioritize investments based on your maturity level.

## Data foundations
- Data that is not ready is a feasibility gap. Pause and fix the data at the source.
- Data silos block AI. You need a data strategy, clear data ownership and data sharing frameworks before you scale.
- The most successful AI projects start with a strong data and cloud foundation.

## Leading change
- You need an executive sponsor, aligned leaders, and AI champions inside the teams.
- Teams must be cross-functional: business, technical, legal and compliance, with clear responsibilities.
- When employees fear losing their jobs: communicate openly about timelines, expectations and impact on roles. Offer upskilling. Move people from manual tasks to supervising and working with AI, using human strengths like critical thinking, empathy and creativity.
- When the culture is afraid of risk and failure: visible sponsorship, quick wins, safe spaces to experiment like proofs of concept and hackathons, and celebrating what was learned.
- Grow AI literacy with proof of concept programs, hackathons, role-based training and responsible AI training.

## Scaling from pilots to the enterprise
- The exam guide phases: envision, experiment, launch, scale.
- Start with short-term wins that build credibility, then grow to enterprise deployment in phases.
- An AI Center of Excellence shares patterns, standards and advice. It must enable teams, not become a bottleneck.
- Operating models: centralized means the center of excellence controls everything; it is consistent but slow at scale. Federated means business units own their work under shared standards; it fits large companies with mature IT governance. Hub and spoke means a central team runs shared services and each business unit runs its own work.
- Scenario: every project waits months for the center of excellence. Answer: move the center from doing everything to enabling, with shared standards, platforms and guardrails, and move toward federated or hub and spoke.
- To go from experiment to production you need governance requirements, operations requirements like monitoring, support, cost and a service owner, plus a KPI proven against the baseline.
- Keep long-term value with continuous feedback and success metrics reviewed on a schedule.
- Before scaling a successful pilot, check: real improvement versus baseline, cost at scale because inference grows with use, data and people readiness in other teams, governance, and business continuity.

## AWS Cloud Adoption Framework for AI (CAF-AI)
- It is a mental model for getting business value from AI as the organization matures. It extends the regular AWS Cloud Adoption Framework and helps you go beyond a single proof of concept.
- Six perspectives. Business perspectives: Business, People and Governance. Technical perspectives: Platform, Security and Operations.
- Four NEW capabilities, one in each of the first four perspectives:
  - Business: Generative AI.
  - People: ML Fluency, a shared language between business and technical teams.
  - Governance: Responsible use of AI.
  - Platform: AI Lifecycle Management and MLOps.
  Security and Operations only enrich existing capabilities.
- Who owns what: Business is the CEO and CFO. People is the chief human resources officer. Governance is the chief data officer and chief risk officer. Platform is the CTO and data scientists. Security is the CISO and compliance officer. Operations is site reliability and MLOps engineers.
- The CAF-AI journey phases: Envision, Align, Launch, Scale.
  - Envision: find and rank opportunities with owners and measurable outcomes, and work backwards to the data you need.
  - Align: foundational capabilities, cross-team dependencies, stakeholder concerns and change management.
  - Launch: move pilots from proof of concept to production and show step-by-step value. Failed pilots still teach you something.
  - Scale: grow production pilots into broad, lasting value.
- Watch out: the exam guide says envision, experiment, launch, scale. The CAF-AI says envision, ALIGN, launch, scale.
- The AI flywheel: good data trains a model, the model makes predictions, predictions improve business outcomes, better outcomes bring more customers and usage, and that creates more and better data. Data keeps the flywheel moving.
- Do not try to do everything in one cycle. Pair a big vision with small practical steps and measurable KPIs.
- CAF-AI scenario answers: many proofs of concept and nothing in production means go to Launch then Scale. Stakeholders not aligned means Align and change management. Model stuck on accuracy means improve the data, called Data Curation. Business and tech cannot understand each other means ML Fluency. Unpredictable costs means Cloud Financial Management, because AI costs go up and down like a zig-zag across phases. Unexpected behavior in production means Incident and Problem Management.

## Final checklist for exam day
1. Pick the strategist's decision, not the engineer's task.
2. Outcome, then feasibility, then budget.
3. Rules before AI, prompt before RAG, RAG before fine-tuning.
4. Build for your own data, buy for speed, partner for missing skills.
5. Baseline first. Scale, pause with a date, or stop. Ignore sunk cost.
6. Responsible AI by design, human in the loop for high impact.
7. Readiness is your weakest area.
8. The center of excellence enables, it does not block.
