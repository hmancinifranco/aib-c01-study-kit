# Episode 2 - Domain 2: AI Strategy and Business Value Creation (28% of the exam, the biggest domain)
Exam context (mention briefly, once): AWS Certified AI Business Strategist, exam AIB-C01. 85 questions. Passing score 700 out of 1000. Compensatory scoring: you pass on the total, not per domain. No penalty for guessing, so never leave a question blank. Golden rule for every question: pick the answer a business strategist would own, not the task an engineer would execute.

## Picking use cases
- A real use case has three parts: the AI capability, the mechanism (how the work changes), and the business outcome. If one part is missing, it is a wish, not a use case.
- Decide in this order: outcome first, then feasibility, then budget. Starting with the technology or the budget is the classic mistake.
- Rank a portfolio with four criteria: business value, feasibility, sustainability (can we run and fund it for its whole life), and strategic alignment.
- High-impact areas named in the exam guide: customer operations, sales and marketing, research and development, and software development.
- Work backwards from the customer: who is the customer, what is the problem, what is the most important benefit, how do we know what they need, and what does the experience look like.

## Build, buy or partner
- Build when your advantage is your own data or your own logic.
- Buy when you need speed and the capability does not make you different.
- Partner when you lack expertise you cannot hire in time.
- Decide per use case, not with one company-wide policy.
- Trap: if skills are missing, the answer is buy or partner. "Wait until we hire" and "cancel the project" are distractors.

## Measuring value
- Measure a baseline before launch. Without a baseline, an improvement is a claim, not evidence.
- Use tangible KPIs, like lower cost and more revenue, and intangible KPIs, like customer satisfaction and employee productivity.
- A good business KPI does not measure inputs like headcount or budget, and does not measure infrastructure like uptime or latency.
- Leading indicators show up in months one to three: adoption, quality trend, delivery milestones. Lagging indicators, like cost and revenue impact, take months.
- Attribution means proving the AI caused the change, not just that the number moved. For example, use a control group or an A/B test.
- ROI equals value gained minus total cost, divided by total cost. Total cost includes running costs: inference, monitoring and people, not only the build.
- Generative AI is billed per token for as long as it runs. The right spend is what the KPIs justify, not the lowest possible spend.

## Pilots
- Every pilot ends in one of three decisions: scale, pause with a fix and a date, or terminate.
- Money already spent is never a reason to continue. That is the sunk cost trap.
- Pilot purgatory is when many proofs of concept never reach production. Avoid it with success criteria from day one, decision dates, and a production plan that includes governance and operations.
- Quiet drain: projects nobody reviews that keep eating budget.

## Competitive advantage
- A durable advantage comes from your own data and the flywheel it creates: more use, more data, better model, more value.
- Being first, spending more, or building instead of buying are NOT durable advantages on their own.
- Switching AI platforms changes the bill, not the business outcome. Check business continuity, total migration cost, data readiness and performance impact first.
- Match the investment level to industry maturity and to what competitors are doing.

## AWS services at a business level
- Amazon Bedrock: managed access to many foundation models through one API, with Guardrails and Knowledge Bases. You choose and adapt a model, you do not train from scratch.
- Amazon SageMaker AI: build, train and deploy your own models when the model itself is your advantage.
- Amazon Quick: a ready-made AI assistant for business users on company data, respecting each user's permissions. A "buy" option and an approved path against shadow AI.
- Amazon Bedrock AgentCore: run agents in production at scale with built-in security.
- Kiro: build and specify agents and software.
- Pre-trained AI services like Comprehend, Textract and Transcribe: the "buy" option for capabilities that do not make you different.
- AWS Marketplace: buy third-party AI software and partner services on your AWS bill.

## Cost tools
- AWS Pricing Calculator: estimate before you build.
- AWS Cost Explorer: see real spend. Tag every initiative.
- Savings Plans: a one or three year commitment for lower prices. Good for steady workloads, not for early pilots.
- Pricing models: pay per use or per token, pay per instance or capacity, or pay per user seat.

## Three things to remember
1. Outcome, then feasibility, then budget.
2. Baseline first, then KPIs, then attribution.
3. Scale, pause with a date, or stop. Never continue because of sunk cost.
