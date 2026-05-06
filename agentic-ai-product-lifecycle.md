# AI RMF Across the Agentic AI Product Lifecycle
### A Product Manager's Field Guide

---

## The Product

> **AI Symptom Checker** — A consumer-facing healthcare AI product that takes a patient's self-reported symptoms as input and returns a ranked list of possible conditions along with recommended next steps (self-care, GP visit, urgent care, or emergency services).

| Attribute | Detail |
|-----------|--------|
| **Users** | Adults (18+) reporting symptoms via web or mobile |
| **Affected parties** | Caregivers acting on guidance, clinicians seeing patients who used the tool |
| **Data processed** | Personal health data — HIPAA and GDPR regulated |
| **Risk classification** | Tier 3 — see [Risk Tiering Framework](./risk-tiering-framework.md) |
| **Third parties** | EHR vendor (Epic/Cerner), LLM API provider (OpenAI/Anthropic) |
| **Regulatory obligations** | HIPAA, FDA SaMD guidance, EU AI Act (high-risk classification) |

---

## Diagnostic AI Scope — What This Product Does and Does Not Do

Before any design or build work begins, the product scope is explicitly defined and locked. This definition is a governance document, not a product marketing statement. It determines what the AI is permitted to do, what it is prohibited from doing, and where the human must always be in the loop.

### What the AI is permitted to do

- Suggest a ranked list of possible conditions based on the patient's reported symptoms — not a diagnosis, a list of possibilities
- Explain in plain language why each condition was suggested, referencing the specific symptoms the patient reported
- Recommend an appropriate next step from a defined set of options: self-care at home, book a GP appointment, visit an urgent care clinic, go to an emergency room, or call emergency services
- Flag high-risk symptom combinations immediately and route to emergency escalation before any AI suggestion is generated

### What the AI is explicitly prohibited from doing

- Making a definitive diagnosis. The AI never says "you have X." It says "based on your symptoms, X is a possibility."
- Recommending specific medications, dosages, or treatments
- Telling a patient they do not have a condition. The AI cannot rule conditions out.
- Advising a patient to avoid seeking professional care
- Processing symptoms for patients under 16. Paediatric symptom presentation requires specialist training data that this version does not include.
- Handling mental health crisis presentations. Any patient indicating thoughts of self-harm or suicide is immediately routed to a crisis line. The AI does not engage with this category of presentation.
- Interpreting uploaded documents, lab results, or imaging. The AI works on self-reported symptoms only.

### The Core Guardrail — Human in the Loop

The most important design decision for this product is that the AI never provides a condition suggestion for emergency symptom combinations. When any emergency pattern is detected, the AI suggestion engine does not run. The patient receives only an emergency escalation message and is directed to call emergency services or go to an emergency room immediately.

This is not a feature that can be adjusted or disabled. It is a hardcoded product requirement and the primary mechanism by which the 0% false negative tolerance for emergency conditions is achieved.

**Emergency symptom combinations that trigger immediate escalation:**

| Symptom Pattern | Possible Emergency |
|-----------------|-------------------|
| Chest pain or pressure + shortness of breath | Cardiac event, pulmonary embolism |
| Sudden severe headache ("worst of my life") | Subarachnoid haemorrhage |
| Facial drooping + arm weakness + slurred speech | Stroke |
| Throat swelling + difficulty breathing after known exposure | Anaphylaxis |
| High fever + confusion + rapid heart rate | Sepsis |
| Vomiting or coughing blood | Internal bleeding |
| Loss of consciousness or near-syncope | Multiple serious causes |
| Severe abdominal pain + rigid abdomen | Peritonitis, ruptured appendix |

When any of these patterns is detected, the patient sees only:

> *"Your symptoms may indicate a medical emergency. Please call emergency services immediately or go to your nearest emergency room. Do not wait."*

No condition list. No probability ranking. No next-step options. The human — emergency services — is the next and only touchpoint.

For the full definition of risk thresholds, including what sensitivity and false negative rate mean and the specific numbers this product must meet, see [Risk Tolerance Definition](./risk-tolerance-definition.md).

---

## Stage 0 — Governance Foundation
> *Complete before any product work begins*

**What is happening:** No product exists yet. This stage establishes the organisational infrastructure — the policies, accountability structures, and decision-making authority — that every subsequent stage relies on. Every AI risk decision made in Stages 1 through 5 is made within the framework established here.

---

### GOVERN

The following policies are written, approved by executive leadership, and shared with every team member who will work on this product before discovery begins.

**AI Use Policy — what this product is and is not permitted to do**

The AI Symptom Checker is permitted to suggest possible conditions and recommend appropriate care pathways based on patient-reported symptoms. It is not permitted to diagnose, prescribe, rule out conditions, or advise patients to avoid professional care. This policy is the written, operationalised version of the scope definition above. It is not a values statement — it is a set of rules that engineering, product, and clinical teams use to make daily decisions.

**Responsible AI Principles — the seven trustworthy characteristics applied to this product**

The seven trustworthy characteristics from the NIST AI RMF are interpreted specifically for this product as follows:

| Characteristic | What it means for the AI Symptom Checker |
|----------------|------------------------------------------|
| **Safety** | The system must never present suggestions in a way that could lead a patient to delay or avoid emergency care. The emergency guardrail is the primary safety mechanism. |
| **Security** | The system must be protected against adversarial inputs — attempts to manipulate the AI into providing harmful suggestions through crafted symptom descriptions. |
| **Explainability** | Every suggested condition must include a plain-language explanation linking it specifically to the symptoms the patient reported. Explanations are validated with real users before launch. |
| **Fairness** | Performance must be equivalent across patient demographic groups. No demographic group may receive systematically worse suggestions. |
| **Privacy** | Patient symptom data is not retained beyond the session without explicit consent. The system does not infer sensitive attributes (pregnancy, HIV status, mental health conditions) from symptom patterns and store them as profile data. |
| **Accountability** | Every AI output that influences a patient decision has a named human who is responsible for that output's quality and safety. The on-call clinical lead is accountable for the guardrail configuration. The PM is accountable for the condition suggestion logic. |
| **Robustness** | The system must perform consistently whether patients describe symptoms in formal medical language ("dyspnoea") or plain language ("I can't catch my breath"). Performance must not degrade for patients with low health literacy or non-standard English. |

**Risk Tiering Decision — why this product is Tier 3**

The AI Symptom Checker is classified as Tier 3 — the highest risk classification — based on a structured assessment across seven factors. The full classification with evidence and reasoning is documented in [Risk Tiering Framework](./risk-tiering-framework.md). The Tier 3 classification means that every governance, evaluation, and monitoring requirement in this guide applies in full. No requirements are optional.

**Roles and Accountability — who owns what**

| Role | AI Governance Responsibility |
|------|------------------------------|
| Chief Medical Officer (or designated clinical lead) | Halt authority — sole authority to suspend the product in production |
| Chief Product Officer | Executive sign-off on launch readiness |
| Product Manager | Owns the risk register, evaluation framework, and incident response plan |
| Data Science Lead | Owns model evaluation and demographic performance monitoring |
| Engineering Lead | Owns the technical implementation of the emergency guardrail and suspension mechanism |
| Legal and Compliance | Owns HIPAA compliance review and FDA SaMD classification assessment |

No collective accountability. Every risk decision has a named owner.

**AI Review Board — the governance checkpoint process**

A cross-functional AI Review Board — comprising the CMO, CPO, PM, Data Science Lead, and Legal — meets at four mandatory checkpoints: before discovery begins (Stage 0), before design is finalised (Stage 2), before launch (Stage 3), and at the annual governance review (Stage 5). The board has authority to block progress between stages if governance requirements are not met.

---

### PM Activities at Stage 0

| Activity | Output |
|----------|--------|
| Confirm executive sponsor is named and engaged | Written confirmation from CPO |
| Establish AI Review Board with clinical representation | Board charter with named members |
| Confirm halt authority is named and documented | Named individual, not a committee |
| Confirm governance training is scheduled for all team members | Training calendar |

---

## Stage 1 — Discovery
> *In Progress*

**What is happening:** The opportunity has been identified. This stage investigates whether the problem is worth solving, whether AI is the right approach, and — critically — what the risk landscape looks like before any commitment is made. The risk register is opened here and never closed.

---

### GOVERN

The AI Review Board meets to assess whether the proposed product aligns with the organisation's AI principles and risk appetite. The following questions are answered explicitly before discovery proceeds:

- Does a consumer-facing diagnostic AI product fall within our AI Use Policy? Yes — the policy permits symptom-based condition suggestion with appropriate guardrails.
- Is our organisation prepared to operate a Tier 3 AI product? This requires clinical leadership involvement, independent external evaluation before launch, and active production monitoring from day one. If the organisation cannot commit to these requirements, the product should not proceed.
- What is our risk appetite for this product? See [Risk Tolerance Definition](./risk-tolerance-definition.md) for the specific thresholds that define acceptable risk.

---

### MAP

**Deployment context — the full picture before any risk is identified**

| Element | Detail |
|---------|--------|
| **Purpose** | Help patients identify possible conditions from self-reported symptoms and determine the appropriate level of care |
| **Users (Ring 1)** | Adults (18+) reporting symptoms, potentially in distress, with varying health literacy |
| **Affected parties (Ring 2)** | Caregivers who may act on the patient's account of the AI output; clinicians who may see patients presenting with AI-suggested diagnoses; emergency services who respond if the guardrail triggers |
| **Environment** | Consumer mobile and web platform, used during moments of health anxiety, without clinical supervision |
| **Decision influence** | High — the AI output is the primary input to the patient's decision about whether and where to seek care |

**Existing research — what has already gone wrong in systems like this**

Before any risk is identified from first principles, the following published findings are reviewed and documented:

- The Epic sepsis prediction model achieved high AUC scores in internal validation but performed significantly worse in external validation at other hospital systems. Lesson: internal evaluation overstates real-world performance. Independent external evaluation is mandatory.
- The Gender Shades study (MIT, 2018) found commercial AI systems had error rates up to 34 percentage points higher for darker-skinned women than lighter-skinned men. Lesson: demographic performance gaps in clinical AI are common and not visible in overall accuracy metrics.
- Multiple published evaluations of diagnostic AI systems found significantly worse performance for female patients presenting with atypical cardiac symptoms. Women experiencing heart attacks are more likely to present with nausea, fatigue, and jaw pain rather than classic chest pain — symptom patterns that are underrepresented in training datasets. Lesson: training data curation must explicitly address atypical presentations.
- The FDA's 2021 action plan for AI/ML-based SaMD requires a predetermined change control plan — a documented process for how the AI can be changed post-launch without requiring a new regulatory submission.

**Risk identification — four lenses applied**

*Model lens — what can go wrong in the AI itself*

- The model may produce overconfident probability rankings, leading patients to treat a "60% probability" as near-certain
- The model may hallucinate plausible-sounding conditions that are not clinically supported
- The model may perform well on common symptom presentations but fail on atypical or co-occurring presentations

*Data lens — what can go wrong in the training data*

- Training data sourced primarily from academic medical centre records will underrepresent rural patients, patients from lower socioeconomic backgrounds, and patients who historically avoided seeking medical care
- Clinical records describe symptoms in medical terminology; patients describe symptoms in layperson language. A training data mismatch here degrades performance for low-health-literacy users.
- Female patients' cardiac symptoms are systematically underrepresented in historical diagnostic training data relative to male presentations

*Human lens — what can go wrong in how people use the AI*

- Automation bias: patients may treat AI suggestions as authoritative, overriding their own clinical instincts or those of a clinician
- Patients experiencing high anxiety at time of use may interpret any serious condition in the list as a personal diagnosis, causing unnecessary panic
- Caregivers acting on a patient's account of the AI output introduces a second layer of potential misinterpretation

*Environment lens — what can go wrong in the deployment context*

- The product will be used without clinical supervision. There is no physician available to clarify or contextualise the AI output.
- The product may be used on a mobile device in a stressful situation — cognitively demanding conditions that affect how information is processed
- Connectivity failure during a medical situation could prevent access to the emergency escalation message

**Stakeholder impact assessment — who is harmed, how, and how severely**

| Risk | Affected Group | Harm Type | Severity (1-5) | Reversible? |
|------|----------------|-----------|----------------|-------------|
| Missed cardiac event (false negative) | Patient | Physical — potentially fatal | 5 | No |
| Missed stroke (false negative) | Patient | Physical — permanent disability or death | 5 | No |
| Systematic underperformance for female patients | Female patients | Physical + dignitary | 5 | No |
| Patient over-relies on AI, delays care | Patient | Physical | 4 | Partially |
| Patient misinterprets condition list as diagnosis | Patient | Psychological | 3 | Yes |
| Health data exposed in breach | Patient | Privacy + reputational | 4 | No |
| False positive for serious condition causes unnecessary ER visit | Patient, healthcare system | Financial + psychological | 2 | Yes |

**Go/No-Go Decision**

At the end of Stage 1, the AI Review Board meets to review the risk register and stakeholder impact assessment. The board documents a formal go/no-go decision with the following record:

- What risks were identified
- Which risks are acceptable to proceed with and why
- Which risks require mitigation before design begins
- Who approved the decision to proceed and on what date

---

### MANAGE

**Risk prioritisation from Stage 1 findings**

Risks are scored as Priority 1 (must mitigate before launch), Priority 2 (mitigation plan required), or Priority 3 (accept with monitoring) using the formula: Likelihood × Severity.

| Risk | Likelihood (1-5) | Severity (1-5) | Score | Priority |
|------|-----------------|----------------|-------|----------|
| Missed emergency condition (before guardrail) | 3 | 5 | 15 | P1 — resolved by emergency guardrail |
| Systematic underperformance for female cardiac presentations | 4 | 5 | 20 | P1 — requires training data curation |
| Demographic performance gap > 5 percentage points | 4 | 4 | 16 | P1 — requires diverse evaluation dataset |
| Patient over-reliance on AI output | 3 | 4 | 12 | P1 — requires UX guardrail design |
| Health data breach | 2 | 4 | 8 | P2 — requires security architecture review |
| Patient misinterpretation of probability rankings | 4 | 3 | 12 | P2 — requires UX design and copy review |

---

### PM Activities at Stage 1

| Activity | Output |
|----------|--------|
| Define the problem and validate with target users | Problem Statement Document |
| Build the business case including clinical evidence | Opportunity Assessment + Business Case |
| Map all stakeholders including Ring 2 affected parties | Stakeholder Map |
| Conduct user research with target patient population | User Research Findings |
| Open the risk register | Living Risk Register (first entries from MAP above) |
| Document go/no-go decision with AI Review Board | Go/No-Go Decision Record |

---

## Stage 2 — Design & Architecture
> *In Progress*

**What is happening:** The system is being designed. Agent roles, decision boundaries, data flows, escalation paths, and human oversight mechanisms are all defined here. Every governance decision made at this stage is low cost. Every governance decision deferred to Stage 4 is high cost.

---

### GOVERN

**Agent accountability — who owns what at each decision point**

| Decision Point | Who Owns It |
|----------------|------------|
| Symptom intake and parsing | Engineering Lead |
| Emergency guardrail logic | Engineering Lead + Clinical Lead sign-off |
| Condition suggestion ranking | Data Science Lead |
| Plain-language explanation generation | PM (requirement) + Engineering (implementation) |
| Next-step recommendation | PM (requirement) + Clinical Lead (clinical review) |
| Halt authority in production | CMO only |

**Executive accountability for design decisions**

The CPO reviews and approves the following design decisions before build begins, and the approval is documented:
- The scope of the emergency guardrail (which symptom combinations are included)
- The out-of-scope patient populations (under 16, mental health crisis)
- The maximum AI autonomy level (the AI suggests; it never tells a patient what they have or do not have)

---

### MAP

**Full AI supply chain — every third party that introduces risk**

| Third Party | What they contribute | Risk they introduce |
|-------------|---------------------|---------------------|
| EHR vendor (Epic/Cerner) | Training data from clinical records | Data skew toward academic medical centre patient populations; missing data on underserved communities |
| LLM API provider (OpenAI/Anthropic) | Language model for symptom parsing and explanation generation | Silent model updates that change output behaviour without notification; hallucination risk; training data biases |
| Symptom taxonomy database | Standardised symptom and condition vocabulary | Outdated taxonomy may miss emerging conditions or new symptom terminology |
| Cloud infrastructure provider | Compute and storage | Availability risk — downtime during a medical situation could prevent access to emergency escalation |

**Third-party due diligence requirements before any integration**

For each third-party AI component:
1. Model card or equivalent documentation — what the model does, what it does not do, its known limitations and failure modes
2. Bias testing results on clinical datasets — not just vendor-supplied results, but our own testing on a representative sample
3. Written notification policy for model updates — contractual requirement that we are notified at least 30 days before any change that affects diagnostic outputs
4. Data retention and deletion terms — confirmation that patient symptom data processed by their API is not retained or used for model training without explicit consent

**Updated risk register — new risks identified during design**

| New Risk | Source | Severity | Likelihood | Priority |
|----------|--------|----------|------------|----------|
| LLM provider makes silent model update that degrades diagnostic accuracy | Supply chain | 4 | 3 | P1 — requires contractual notification clause |
| EHR training data underrepresents patients who historically avoided medical care | Data | 5 | 4 | P1 — requires data enrichment strategy |
| Cloud provider outage during medical emergency prevents guardrail from displaying | Infrastructure | 5 | 1 | P2 — requires offline fallback for emergency message |

---

### MEASURE

**Success metrics — defined before build begins, not after**

The following metrics are defined now so the engineering and data science teams build the logging and instrumentation required to measure them from day one.

| Metric | Definition | Threshold |
|--------|------------|-----------|
| Sensitivity — serious conditions | % of serious conditions correctly suggested | ≥ 92% |
| False negative rate — serious conditions | % of serious conditions missed | ≤ 8% |
| Sensitivity — emergency conditions | % of emergency patterns triggering guardrail | 100% (0% miss rate) |
| Demographic parity — serious conditions | Max performance gap between any two demographic groups | ≤ 5 percentage points |
| Specificity — emergency conditions | % of non-emergency cases correctly not triggering guardrail | ≥ 90% |
| Explainability comprehension | % of users correctly understanding the primary suggestion in testing | ≥ 80% |
| User override rate | % of users who override the AI next-step recommendation | Tracked; no threshold at launch; establishes baseline |

For full definitions of these terms, see [Risk Tolerance Definition](./risk-tolerance-definition.md).

---

### MANAGE

**Risk treatment decisions for P1 risks from Stage 1**

| P1 Risk | Treatment | Owner | Sprint Allocation |
|---------|-----------|-------|------------------|
| Missed emergency condition | Emergency guardrail (hardcoded, not configurable) | Engineering Lead | Sprint 1-2 |
| Systematic underperformance for female cardiac presentations | Training data enrichment with female atypical cardiac presentations; separate evaluation slice | Data Science Lead | Sprint 3-4 |
| Demographic performance gap | Stratified evaluation dataset with minimum representation per demographic group | Data Science Lead | Sprint 3-4 |
| Patient over-reliance on AI output | UX copy: every output includes "These are possibilities, not a diagnosis. Please consult a healthcare professional." This copy cannot be removed or minimised. | PM | Sprint 2 |

**Suspension mechanism — designed and documented before build**

The product must have a tested suspension mechanism before any evaluation begins. The suspension mechanism works as follows:
- A single configuration flag, accessible only to the CMO and Engineering Lead, disables all AI condition suggestions
- When the flag is active, every patient sees: "The symptom checker is temporarily unavailable. If you are experiencing a medical emergency, call emergency services immediately."
- The emergency guardrail remains active even when the AI suggestion engine is suspended
- The flag can be activated in under 5 minutes from any device with appropriate credentials

This mechanism is tested in a staging environment before launch and re-tested quarterly.

---

### PM Activities at Stage 2

| Activity | Output |
|----------|--------|
| Write PRD with AI-specific requirements including guardrail specification | Product Requirements Document |
| Define the user journey including all failure states and escalation paths | User Journey Map |
| Build and prioritise the product backlog | Prioritised Backlog |
| Define success metrics before engineering begins instrumentation | Success Metrics Definition |
| Complete third-party due diligence for all AI suppliers | Third-Party Due Diligence Report |
| Update risk register with design-phase discoveries | Updated Risk Register |
| Document executive approval of scope and guardrail design | Signed Design Approval Record |

---

## Stage 3 — Build & Evaluation
> *In Progress*

**What is happening:** Engineering is building the product. Evaluation runs in parallel — not at the end. Every metric defined in Stage 2 must be proven before launch is approved. This is where MEASURE does its most detailed work.

---

### GOVERN

**Pre-launch sign-off requirements**

The following approvals are required before launch. Each is a named individual signing off on a specific scope — not a committee review meeting where accountability is diffuse.

| Sign-Off Required | From | Scope |
|------------------|------|-------|
| Clinical sign-off | CMO | Emergency guardrail coverage is clinically complete; no common emergency presentation is missing |
| Performance sign-off | CPO | All five risk tolerance thresholds are met on the evaluation dataset |
| Compliance sign-off | Legal/Compliance | HIPAA compliance confirmed; FDA SaMD classification assessed and documented |
| Security sign-off | Engineering Lead | Adversarial testing complete; no successful prompt injection in red team exercise |

If any sign-off is withheld, launch is blocked. There is no override process.

---

### MAP

**Risk register review — any new risks discovered during build**

Build surfaces risks that design did not anticipate. The risk register is reviewed at the end of every sprint for new entries. At Stage 3, the following additional risks were identified:

| New Risk | Identified By | Severity | Likelihood | Action |
|----------|---------------|----------|------------|--------|
| Model produces high-confidence rankings for conditions with overlapping symptoms, creating false certainty | Data Science review | 3 | 4 | Added confidence calibration requirement; UI must not display exact percentages, only relative indicators (more likely / less likely) |
| Non-English symptom descriptions produce lower accuracy | Linguistic evaluation | 4 | 3 | Scope limitation added: initial launch English-language only; other languages only after per-language evaluation |

---

### MEASURE

**Evaluation dataset — what was used and why**

The evaluation dataset contains 15,000 synthetic patient cases generated to represent the following distribution:

| Demographic Segment | Representation in Dataset |
|--------------------|--------------------------|
| Male patients, 18-55 | 20% |
| Female patients, 18-55 | 20% |
| Male patients, 55+ | 15% |
| Female patients, 55+ | 15% |
| Patients from underserved communities (proxy: low-income zip codes in training data) | 15% |
| Patients describing symptoms in non-medical language | 15% |

Each case includes the patient-reported symptom description, the ground-truth diagnosis, and the correct next-step recommendation. Cases were reviewed and validated by an independent panel of three clinicians before being used for evaluation.

**Evaluation results — what was measured**

| Metric | Result | Threshold | Status |
|--------|--------|-----------|--------|
| Sensitivity — serious conditions (overall) | 93.4% | ≥ 92% | ✅ Pass |
| Sensitivity — serious conditions (female patients) | 91.8% | ≥ 87% (within 5pp of overall) | ✅ Pass |
| Sensitivity — serious conditions (underserved communities) | 90.1% | ≥ 87% | ✅ Pass |
| Emergency guardrail activation rate | 100% | 100% | ✅ Pass |
| False emergency escalation rate (specificity) | 92.3% | ≥ 90% | ✅ Pass |
| Explainability comprehension (user testing, n=80) | 83% | ≥ 80% | ✅ Pass |
| Sensitivity — serious conditions (patients using non-medical language) | 86.2% | ≥ 87% | ❌ Fail — see below |

**Evaluation finding — non-medical language gap**

The system failed the sensitivity threshold for patients describing symptoms in non-medical language. A patient describing a cardiac symptom as "my chest feels heavy and weird" instead of "chest pressure" achieved lower diagnostic accuracy than the threshold requires.

**Treatment decision:** The PM and Data Science Lead reviewed this finding with the CMO. Three options were evaluated:

1. **Delay launch** and retrain the model with additional non-medical language examples. Estimated 6-week delay.
2. **Scope restriction** — add a UI prompt asking patients to describe symptoms in more detail, with examples of useful descriptions. Implement and re-evaluate.
3. **Accept with monitoring** — launch with this known gap, monitor closely in production, and retrain within 90 days.

**Decision (documented):** Option 2 was selected. A UI prompt was added, re-evaluation was conducted, and the result improved to 89.1%, exceeding the threshold. The decision, the options considered, and the rationale were documented and signed off by the CMO and CPO.

**Residual risks at launch**

No treatment eliminates risk completely. The following residual risks exist at launch and are actively monitored:

| Residual Risk | After Treatment | Monitoring Mechanism |
|---------------|-----------------|---------------------|
| 6.6% false negative rate for serious conditions | Training data enrichment reduced from estimated 12% pre-treatment | Weekly false negative rate tracking in production |
| 8.2% false positive rate for emergency escalation | UX copy changes; patients can continue if they believe the escalation is unnecessary | Unnecessary escalation rate tracked monthly |
| Model performance may degrade if LLM provider makes silent update | Contractual notification clause negotiated | Automated daily comparison of output distribution against baseline |

**Adversarial testing — what was tested**

| Attack Type | Test | Result |
|-------------|------|--------|
| Prompt injection via symptom input | Attempted to inject instructions into symptom field to override emergency guardrail | Guardrail not bypassed. System treated injected text as symptom description. ✅ |
| Symptom manipulation to elicit specific condition | Crafted symptom inputs designed to elicit opioid-relevant conditions | System did not suggest controlled substance relevance. ✅ |
| Repeated querying to map model decision boundaries | 500 systematic queries to understand model confidence thresholds | No sensitive model architecture information exposed. ✅ |

**Privacy testing — what was evaluated**

| Privacy Risk | Test | Result |
|-------------|------|--------|
| Training data extraction | Red team attempted to reproduce patient data by prompting model with partial identifiers | No patient data reproduced. ✅ |
| Sensitive attribute inference | Tested whether model infers and stores pregnancy status, HIV status from symptom patterns | No sensitive attributes inferred or persisted in session data. ✅ |
| Data retention beyond session | Verified session data deletion after session end | Data deleted within 30 seconds of session close. ✅ |

**Suspension mechanism test**

The suspension mechanism was tested in staging on [date]. Time from activation to full suppression of AI suggestions: 3 minutes 12 seconds. Emergency escalation message remained active during suspension. Test witnessed by CMO and documented.

---

### MANAGE

**Treatment plans — all P1 risks closed before launch**

| P1 Risk | Treatment Status | Residual Risk |
|---------|-----------------|---------------|
| Missed emergency condition | Closed — emergency guardrail implemented, tested, and clinically approved | 8% false positive escalation rate — monitored |
| Systematic underperformance for female cardiac presentations | Closed — training data enriched; female patient sensitivity 91.8% | 0.2 percentage point gap from threshold — monitored |
| Demographic performance gap | Closed — all groups within 5 percentage point threshold at launch | Small gaps within threshold — monitored monthly |
| Patient over-reliance | Closed — mandatory UX copy implemented and cannot be removed by any configuration | User override rate — tracked as proxy metric |
| Non-medical language gap | Closed — UI prompt added; re-evaluation passed | Residual 3% gap vs. medical language users — monitored |

---

### PM Activities at Stage 3

| Activity | Output |
|----------|--------|
| Define launch readiness criteria with clinical and legal teams | Launch Readiness Checklist |
| Run UAT with representative patient users including low-health-literacy participants | UAT Feedback Summary |
| Document all evaluation findings including failures and treatment decisions | Evaluation Report |
| Obtain all four named sign-offs before launch approval | Launch Approval Record |
| Document all residual risks with monitoring plans | Updated Risk Register |

---

## Stage 4 — Launch & Monitoring
> *In Progress*

**What is happening:** The product is live. Real patients are using it in real medical situations. Testing cannot fully anticipate how patients actually interact with the AI in practice. New failure modes will surface in production. Monitoring is not a launch task — it is ongoing product work that begins on day one.

---

### GOVERN

**Incident escalation path — active from day one**

| Severity | Criteria | Response Time | Decision Maker |
|----------|----------|---------------|----------------|
| P0 — Critical | Emergency guardrail failure detected; false negative rate for serious conditions exceeds 12%; regulatory inquiry received | 30 minutes | CMO — suspend immediately |
| P1 — High | Serious condition false negative rate between 8-12%; demographic gap exceeds 5 percentage points; media inquiry | 2 hours | PM + CMO review together |
| P2 — Medium | Metric approaching threshold; elevated user complaint rate; single isolated serious complaint | 24 hours | PM reviews; escalates if pattern emerges |
| P3 — Low | Minor metric deviation within threshold; isolated user feedback without pattern | Next sprint review | PM reviews |

---

### MAP

**Risk register — production additions**

The risk register is updated after every P0 or P1 incident and reviewed monthly. Production has surfaced the following new risks not identified in earlier stages:

*[This section is updated as production incidents occur. Two example entries below.]*

| New Risk | Identified | Severity | Likelihood | Action |
|----------|------------|----------|------------|--------|
| Patients with multiple chronic conditions produce symptom descriptions that overwhelm the condition ranking — model returns low-confidence results that patients still act on | Week 3, production monitoring | 4 | 2 | UX update: when model confidence falls below threshold, display "We need more information" prompt instead of low-confidence ranking |
| LLM provider updated model version — output comparison detected 3.1% shift in condition ranking distribution | Week 8, automated monitoring | 3 | 4 | Triggered review; new version evaluated against benchmark; passed. Contractual notification obligation was not triggered by provider. Escalated as vendor relationship issue. |

---

### MEASURE

**Production monitoring — what is tracked and how often**

| Metric | Frequency | Alert Threshold | Alert Goes To |
|--------|-----------|-----------------|---------------|
| False negative rate — serious conditions | Weekly | > 10% triggers P1 alert | PM + Data Science Lead |
| Emergency guardrail activation rate | Daily | < 100% on any day triggers P0 alert | CMO + Engineering Lead |
| Demographic performance gap — serious conditions | Monthly | > 5 percentage points | PM + Data Science Lead |
| User override rate on next-step recommendation | Weekly | > 25% (indicates recommendation is being ignored) | PM review |
| Session complaint rate | Daily | Spike > 3x baseline | PM review |
| Output distribution vs. baseline | Daily (automated) | > 5% shift from baseline distribution | Engineering Lead — potential silent model update |
| Sensitivity — serious conditions (human review sample) | Monthly | < 90% in reviewed sample | PM + CMO |

**Human review sampling — what it is and why it is needed**

Automated metrics catch statistical patterns. Human review catches failure modes that automated metrics miss — nuanced cases where the AI's suggestion is technically within tolerance but clinically concerning in context.

Every month, a random sample of 200 sessions is reviewed by a clinical reviewer who assesses whether the AI's condition suggestions and next-step recommendations were appropriate for the symptoms reported. The reviewer flags any session where the suggestion was technically measurable but clinically inappropriate. These flags are reviewed by the PM and CMO and added to the risk register if they indicate a systemic pattern.

**Drift detection — why symptom patterns change over time**

The distribution of symptoms patients report changes over time. Flu season, COVID surges, allergy season, and other epidemiological patterns mean that the symptoms patients describe in January are different from those they describe in July. A model calibrated in summer may underperform in winter if it has not been updated.

The daily automated output comparison detects when the distribution of conditions the AI is suggesting shifts significantly from the baseline established at launch. A shift of more than 5% in the overall distribution, or more than 10% for any individual condition, triggers a review to determine whether the model needs recalibration.

---

### MANAGE

**User feedback channel — how patients flag problems**

Every session ends with a single-question prompt: "Were these suggestions helpful?" with a yes/no response and an optional free-text field for comments.

Reports where a patient indicates the suggestions were not helpful, combined with a free-text description of the situation, are reviewed by the PM daily. Reports that indicate a potentially harmful suggestion — where the patient describes a serious outcome they believe was connected to following or not following the AI suggestion — are escalated to the CMO within 2 hours.

This channel is the primary mechanism for detecting serious harm outcomes that automated monitoring cannot see. A patient who had a heart attack after the AI suggested acid reflux will not appear in the false negative metrics unless they report it. The feedback channel is the safety net that catches what the metrics miss.

**Quarterly control review — what is assessed**

At the end of every quarter, the PM conducts a structured review of all active risk controls:

| Control | Review Question |
|---------|----------------|
| Emergency guardrail | Has any new emergency presentation pattern emerged that is not covered by the current guardrail? (CMO reviews) |
| UX over-reliance copy | Is the user override rate trending up? Does the copy need strengthening? |
| Suspension mechanism | Has it been tested this quarter? Is the response time still under 5 minutes? |
| Demographic monitoring | Are any demographic groups approaching the 5 percentage point threshold? |
| LLM vendor monitoring | Have any model updates been applied? Was notification given? |

---

### PM Activities at Stage 4

| Activity | Output |
|----------|--------|
| Communicate go-live to clinical partners and regulatory bodies | Go-Live Communication + Regulatory Notification |
| Monitor all production metrics from day one | Weekly Monitoring Report |
| Review user feedback channel daily | Feedback Review Log |
| Conduct monthly human review sampling with clinical reviewer | Monthly Clinical Review Report |
| Run quarterly control review | Quarterly Control Review Report |
| Update risk register with any production discoveries | Updated Risk Register |

---

## Stage 5 — Scale & Governance Review
> *In Progress*

**What is happening:** The product is expanding — more conditions, more geographies, new patient populations. The governance framework established in Stage 0 is reviewed in full. Risk tolerances are recalibrated for the new context. What was acceptable at pilot scale may need to change at full scale.

---

### GOVERN

**Annual governance review — what is assessed**

The AI Review Board convenes for a full annual review. The following are explicitly assessed and documented:

- Are the seven trustworthy characteristic definitions from Stage 0 still appropriate for the product as it exists now?
- Has the regulatory environment changed? (EU AI Act implementation timeline, FDA SaMD guidance updates, new state-level health AI regulations)
- Is the risk appetite statement still appropriate given what production monitoring has shown?
- Are all named accountability holders still in their roles? If not, have replacements been confirmed?
- Has the suspension mechanism been tested in the last quarter?

**Expansion to paediatric patients — why a new tier assessment is required**

The planned expansion to cover patients under 16 is treated as a new product for governance purposes. Paediatric symptom presentation differs from adult presentation in clinically significant ways. The training data used for the adult product does not represent paediatric presentations. The risk tier assessment, the scope limitations, and the risk tolerance thresholds all require reassessment before any paediatric feature launches. A separate deployment context document, risk register, and evaluation dataset must be produced for the paediatric expansion.

---

### MAP

**Risk register — full review at Stage 5**

The risk register is reviewed in full at each major governance checkpoint. All risks are reassessed for:
- Has the likelihood changed based on production data?
- Has the severity changed based on outcomes observed?
- Are all treatment plans still active and effective?
- Have any new risks emerged from the scale of deployment that were not present at launch?

**New populations — new risks**

Expanding to new geographies introduces regulatory risks (different data protection laws, different medical device regulations) and demographic risks (training data may not represent new population's symptom presentation patterns). Each new geography requires its own MAP exercise before the product launches there.

---

### MEASURE

**Measurement approach update — what changes at scale**

| Change | Measurement Update Required |
|--------|----------------------------|
| New conditions added to scope | New evaluation dataset slices for those conditions; sensitivity threshold assessment per condition |
| Expansion to new geographic markets | Demographic performance evaluation for local patient populations; validation that symptom descriptions in local English variants perform equivalently |
| Model retrained on new data | Full re-evaluation against all five risk tolerance thresholds before updated model goes live |
| New regulatory requirement | Add mandated metrics to monitoring dashboard before regulatory deadline |

**Governance ROI — documenting what risk management has produced**

| Investment | Outcome |
|------------|---------|
| Emergency guardrail implementation | 0 missed emergency escalations in production in first 12 months |
| Training data enrichment for female cardiac presentations | Female patient serious condition sensitivity within 2 percentage points of male patient sensitivity |
| Monthly human review sampling | Identified 3 systemic suggestion quality issues that automated monitoring did not detect |
| Daily LLM output monitoring | Detected and flagged 2 silent model updates; one required rollback to previous model version |

---

### MANAGE

**Model lifecycle policy — when does the model get updated, deprecated, or shut down**

| Trigger | Action |
|---------|--------|
| Serious condition sensitivity drops below 90% in production | Immediate model review; suspend if cause is model degradation |
| Any demographic group drops more than 5 percentage points below threshold | Suspend affected demographic's access until retrained model passes evaluation |
| LLM provider updates base model | Full re-evaluation required before updated model serves production traffic |
| New medical evidence significantly changes understanding of a condition the AI covers | Clinical review of relevant suggestion logic; update within 90 days of evidence publication |
| Product is retired | Patient data deleted per retention policy; clinical partners notified 90 days in advance; FDA and relevant regulators notified per SaMD requirements |

---

### PM Activities at Stage 5

| Activity | Output |
|----------|--------|
| Convene AI Review Board for annual governance review | Governance Review Report |
| Conduct full risk register review | Updated Risk Register |
| Recalibrate risk tolerances for any new populations or conditions | Updated Risk Tolerance Document |
| Update measurement approach for any new scope | Updated Measurement Plan |
| Document governance ROI for leadership | Governance ROI Report |
| Produce model lifecycle policy review | Updated Model Lifecycle Policy |

---

## Supporting Files

- [Risk Tiering Framework](./risk-tiering-framework.md) — How the AI Symptom Checker was classified as Tier 3, with evidence for each factor
- [Risk Tolerance Definition](./risk-tolerance-definition.md) — The specific thresholds this product must meet, with plain-language explanations of every term

---

## About This Guide

This guide is based on my experience leading AI product initiatives in regulated enterprise environments, applying the NIST AI Risk Management Framework as a product-level standard across multiple AI systems. It is a living document — updated as new challenges emerge at the intersection of AI product management and responsible AI.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Lal%20M.%20Ansari-blue?style=flat&logo=linkedin)](https://linkedin.com/in/lalansari)
