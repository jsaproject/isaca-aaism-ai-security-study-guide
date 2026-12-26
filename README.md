# ISACA Advanced in AI Security Management (AAISM) Study Guide and Practice Questions (2026)

Practical open study guide for **ISACA Advanced in AI Security Management (AAISM)**: official exam format, domain weight breakdown, high-yield concepts, and 5 explained practice questions.

> Full interactive study guide and free 20-question timed mock: [PassIT AAISM Study Guide](https://passitstudy.com/en/guides/isaca_aaism/) ([Español](https://passitstudy.com/guides/isaca_aaism/) | [Português](https://passitstudy.com/pt-br/guides/isaca_aaism/))

## Exam format at a glance

- **Exam code:** `AAISM`
- **Vendor:** ISACA
- **Mock format:** 90 questions in 150 minutes
- **Passing threshold:** 56%
- **Official syllabus:** [ISACA official exam guide](https://www.isaca.org/credentialing/aaism)

## Official syllabus domains and weights

Focus your first study sessions on **AI Technologies and Controls** (38% of the exam).

| Domain | Weight |
| :--- | :---: |
| AI Technologies and Controls | 38% |
| AI Governance and Program Management | 31% |
| AI Risk Management | 31% |

## High-yield concepts and exam traps

### Adversarial Defenses

It's like a building: you put a good lock (filters), check who enters (validation), don't leave the keys in the door (privileges), and have cameras (monitoring), because no single method is enough.

The AI adversary attacks training data, inference input, or the model itself. Each attack has a concrete technical defense and a known limitation: there is no perfect defense; layers are combined and monitored.

- Poisoning: more dangerous in data from open sources, crowdsourcing, and third-party models
- Defense in depth: data sanitization + robust training + validation + monitoring
- Adversarial training: improves robustness but does not eliminate the vulnerability and costs resources
- Direct injection (user) vs. indirect injection (document, web, email that the model reads) — indirect is the most dangerous in RAG and agents
- Treat all model output and all retrieved content as untrusted

### Validation, red teaming, explainability and fairness

It is like testing a car before selling it: it is not enough for it to start; you crash it into a wall on purpose (red teaming), measure how much it consumes (metrics), see whether it brakes the same for everyone (fairness), and explain why the engine stopped (XAI).

Validating an AI system means producing evidence that it works as stated in the specification, that it resists attacks, and that it is fair and explainable. It is a continuous process, not a signature at deployment.

- Performance testing: metrics by subgroup (not just the global average), out-of-distribution data
- Robustness and security testing: adversarial, perturbations, extreme inputs, poisoned data
- Red teaming: simulated attack (prompt injection, jailbreak, evasion) and mitigation implementation; adversarial red team vs. trusted red team
- Independent validation: someone other than the developer (separation of security duties)
- XAI: global explainability (what carries weight in the model) and local explainability (why this decision)

### AI governance model

Like in a company, someone decides which AI is used, who is accountable and who is notified if something fails.

AI governance defines who decides, who is accountable and how AI risks are escalated. It must align AI strategy with business strategy, risk appetite and legal obligations.

- Board/senior management: approves strategy, risk appetite, framework policies and resources.
- AI committee: coordinates use cases, priorities, risks, exceptions and escalation.
- System/model/data owner: operational accountability and evidence.
- Security, privacy, compliance and audit: independent control and assurance functions.
- Governance secretariat: maintains the register, minutes, decisions and follow-up.

### AI Risk Process and Appetite

It is like deciding how much risk you accept when crossing the street: first you look for cars, calculate the danger, decide whether to cross, put in a traffic light, and keep watching.

The AI risk management process is continuous and connects context, assets, use cases, third parties, controls, and reporting. It does not end with deployment.

- Identify: systems, models, data, processes, third parties, users, and dependencies.
- Analyze: likelihood, impact, speed, scope, and risk factors.
- Evaluate: compare inherent risk with approved appetite and tolerance.
- Treat: avoid, mitigate, transfer, or accept with controls and owners.
- Monitor: changes, KRIs, incidents, control effectiveness, and residual risk.

### AI Taxonomy

AI is the whole family; ML is the child that learns from examples, DL is the applied child that uses huge networks, GenAI is the one that writes and draws, and the agent is the one that also acts on its own.

- **If the exam says "AI system"**: broad thinking: rules + ML + GenAI, not only ChatGPT
- **"Generative AI" in the question**: looks for output controls, grounding, and human oversight
- **"Autonomous agent"**: looks for action limits, least privilege, and human approval point
- **Foundation model**: pre-trained, reusable, adapted via fine-tuning; inherited risk from provider

> **Tip:** The highest level is always AI; ML, DL, GenAI, and agents are overlapping subsets.

## Sample practice questions (with explanations)

### Question 1

A manufacturer’s AI committee can recommend suspension but has no approved decision rights. A customer-facing agent will enter production next week. What should the sponsor resolve before approval?

- **A.** Ask internal audit to operate the release gate.
- **B.** Let the model supplier choose approval thresholds.
- **C.** Approve the charter’s authority, owners and escalation paths.
- **D.** Increase the committee’s meeting frequency.

<details>
<summary>Show answer and explanation</summary>

**Correct answer: C**

In the AAISM AI Governance and Risk Management domain, accountability and decision authority are prerequisites for approving systems into production. A committee with only an advisory mandate is not a valid governance gate: if it recommends suspension but cannot decide, no one assumes the residual risk of the customer-facing agent. Therefore, the sponsor must approve the charter that grants authority, assigns accountable owners, and defines escalation paths. A) delegates to audit a management function that does not belong to it; B) shifts to the vendor risk decisions that belong to the organization; D) improves meeting cadence without resolving the lack of authority.

</details>

### Question 2

An occupational-safety AI pilot has a technical owner, but no one can approve the consequences of missed hazards. Which gap most directly prevents a defensible use decision?

- **A.** An accountable business/safety risk owner with defined authority.
- **B.** An annual policy acknowledgement from users.
- **C.** A vendor indemnity covering false negatives.
- **D.** A second model architecture for comparison.

<details>
<summary>Show answer and explanation</summary>

**Correct answer: A**

In AAISM content, AI governance requires assigning accountability for business and security risks, not only operational responsibility. A workplace safety pilot with false negatives produces physical and legal harm whose acceptance belongs to a risk role with formal authority, not the model's technical owner. The gap that blocks a defensible decision is the absence of that risk owner with authority to approve or reject use. B) and C) are administrative or contractual controls that do not assign accountability; D) adds technical rigor but leaves the business accountable role unfilled.

</details>

### Question 3

Monitoring confirms staff are exporting confidential plans to an unsanctioned assistant. The response plan authorizes restriction of such export. What is the best combined action?

- **A.** Wait for a usability survey before restricting any export.
- **B.** Restrict the known exposure while investigating unmet workflow needs.
- **C.** Apply sanctions without examining how the work is performed.
- **D.** Publish the same policy again without changing controls.

<details>
<summary>Show answer and explanation</summary>

**Correct answer: B**

AAISM links incident response with continuous improvement and root-cause analysis in AI use. Given confirmed exports to an unauthorized assistant, the plan authorizes restricting that route, so containing the known exposure while investigating why staff resort to it is appropriate. A) postpones containment; C) sanctions without diagnosing and may worsen covert use; D) repeats the policy without changing the controls that failed. The combined action in B) balances protection of confidential data with design of an approved workflow that reduces recurrence.

</details>

### Question 4

A supplier presents ISO/IEC 42001 certification for its AI management system. Procurement asks whether this proves the proposed customer-credit application is lawful and accurate. Which answer is best supported?

- **A.** Replace local testing with the supplier’s management review.
- **B.** Check certificate scope and separately assess the application and legal duties.
- **C.** Treat the certificate as the system’s conformity assessment.
- **D.** Approve the use if the certification body is accredited.

<details>
<summary>Show answer and explanation</summary>

**Correct answer: B**

AAISM distinguishes third-party assurance evidence from assessment of the specific application and applicable legal obligations. ISO/IEC 42001 certifies that an AI management system exists and operates, but its scope may exclude relevant products, data, or countries. Therefore, procurement should verify the certificate's scope and separately assess the credit application and legal compliance. A) replaces local testing with a management review; C) confuses a management certificate with a system conformity assessment; D) assumes that the certification body's accreditation covers aspects the certificate does not certify.

</details>

### Question 5

An organization hosts an unchanged third-party model internally. A reviewer labels it the model’s developer solely because it operates the server. What should the reviewer do?

- **A.** Ask the cloud provider to accept the organization’s deployer duties.
- **B.** Determine the actual model/system role from development, supply, intended use and law.
- **C.** Apply provider obligations to every hosted model automatically.
- **D.** Exclude legal-role analysis because no data leaves the premises.

<details>
<summary>Show answer and explanation</summary>

**Correct answer: B**

In AAISM role analysis, developer, provider, deployer, and user are distinguished based on who develops, supplies, and decides the intended use, not who operates the server. An organization that internally hosts an unmodified model may be a deployer but not a developer. The reviewer must evaluate the facts and applicable law before assigning obligations. A) improperly attempts to shift obligations to the cloud provider; C) automatically applies obligations based on hosting; D) excludes legal analysis based on a data-residency premise that does not determine the role.

</details>

## Continue practicing

- **Full online study guide & flashcards:** [AAISM Study Guide on PassIT](https://passitstudy.com/en/guides/isaca_aaism/)
- **5 more explained exam questions:** [AAISM Free Exam Questions](https://passitstudy.com/en/certifications/isaca_aaism/practice/)
- **Free 20-question timed mock (no sign-up):** [Start free AAISM mock exam](https://passitstudy.com/en/demo/isaca_aaism/#demo)
- **Complete bank (577 explained questions, 120 flashcards, 43 cheat-sheet cards, 3 guide chapters, €2.99 one-time, no subscription):** [AAISM Certification Pack](https://passitstudy.com/en/certifications/isaca_aaism/)

## Disclaimer

Independent exam preparation notes written from public ISACA exam objectives. Not affiliated with or endorsed by ISACA. Contains original practice questions, never leaked dumps.
