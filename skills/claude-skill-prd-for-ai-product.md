---
name: ai-prd
description: "Use this skill when someone wants to build, design, create, or define requirements for any AI product, AI feature, AI system, or AI-powered tool. Triggers include: describing an AI product idea, asking for a PRD for an AI product, mentioning they want to build something with LLMs, agents, machine learning, computer vision, NLP, recommendation systems, or any AI-powered capability. Also triggers when someone describes a problem they want AI to solve, even if they do not explicitly use the word PRD. Examples: I want to build a chatbot that triages patients, we are adding AI to our customer support, help me define requirements for our recommendation engine, I need to write a PRD for our AI assistant. Do NOT use for non-AI software products, general PRD writing without an AI component, or pure data analytics without an AI decision-making layer."
author: "Lal M. Ansari — AI Product Manager | github.com/lansar25/ai-pm-portfolio"
license: "MIT — free to use, share, and adapt with attribution"
version: "1.0"
---

# AI Product Requirements Document (AI PRD) Skill

## Overview

This skill guides Claude through a structured discovery conversation to gather the context needed to write a complete, production-ready PRD for an AI product. The PRD produced by this skill goes beyond standard software PRDs — it includes AI-specific requirements for evaluation frameworks, guardrails, human-in-the-loop design, bias and fairness testing, and responsible AI compliance.

---

## How This Skill Works

When this skill is triggered, Claude does NOT immediately write a PRD. Claude first conducts a structured discovery conversation across three rounds of questions, then generates the complete PRD based on the answers.

The discovery conversation is conversational — not a form. Claude asks questions naturally, listens to the answers, and uses the responses to inform both the next question and the final document. Claude never asks more than three questions at a time.

---

## Phase 1 — Discovery Conversation

### Round 1 — Understanding the Product

Ask these questions first. Wait for answers before proceeding.

1. What problem are you solving, and who has this problem? Describe the person experiencing it — what are they doing today without your AI product, and what goes wrong?

2. What will the AI actually do? Describe the input (what goes into the AI), the process (what the AI does with it), and the output (what the AI produces or decides).

3. Who are the users of this AI product — the people who directly interact with it? And are there other people who are affected by the AI outputs even if they do not use it directly?

---

### Round 2 — Understanding the Stakes

After Round 1 answers are received, ask:

4. What is the worst realistic thing that could happen if the AI gets it wrong? Think about the most vulnerable person using your product in the worst possible moment — what does a bad outcome look like for them?

5. Does a qualified human review the AI output before it causes a real-world consequence, or does the AI output reach the end user or trigger an action directly?

6. What data does the AI use, and is any of it sensitive — personal information, health data, financial data, behavioural data, or data about protected characteristics like race, gender, or age?

---

### Round 3 — Understanding the Context

After Round 2 answers are received, ask:

7. Is this product operating in a regulated industry — healthcare, financial services, insurance, legal, education, or employment? If yes, which regulations apply?

8. What does success look like six months after launch? Give me one or two specific, measurable outcomes that would tell you the product is working.

9. What is the single biggest risk you are worried about that we have not discussed yet?

---

## Phase 2 — Risk Tier Assessment

Before writing the PRD, Claude determines the product risk tier based on the discovery answers. This tier determines how comprehensive the AI-specific requirements sections need to be.

### Risk Tier Determination

Assess the product across four factors using the answers from Phase 1:

**Factor 1 — Consequence of error**
- Low: Wrong output causes inconvenience or minor inefficiency (wrong music recommendation)
- Medium: Wrong output causes financial loss, missed opportunity, or moderate distress (wrong loan pre-qualification)
- High: Wrong output causes physical harm, severe financial loss, legal consequences, or significant psychological harm (wrong medical suggestion, wrong fraud flag that freezes an account)

**Factor 2 — Human oversight before consequence**
- High oversight: A trained human always reviews AI output before any action is taken
- Partial oversight: Human review happens sometimes or only for flagged cases
- No oversight: AI output reaches the end user or triggers actions directly without human review

**Factor 3 — Data sensitivity**
- Low: No personal data, or only non-sensitive aggregated data
- Medium: Personal data that is not sensitive (name, email, browsing behaviour)
- High: Sensitive personal data — health, financial, biometric, protected characteristics

**Factor 4 — Scale of potential harm**
- Low: Affects one user at a time with limited spillover
- Medium: Affects groups of users; a systematic error affects many people simultaneously
- High: Systematic error could affect thousands or millions; harm compounds across the user base

**Tier assignment:**

| Tier | Criteria | PRD Depth |
|------|----------|-----------|
| Tier 1 — Standard | All four factors are Low | Full PRD with standard AI sections |
| Tier 2 — Elevated | One or more factors are Medium; none are High | Full PRD with detailed AI sections |
| Tier 3 — High Risk | One or more factors are High | Full PRD with comprehensive AI sections, external evaluation requirement, mandatory HITL design |

State the tier and the reasoning before writing the PRD.

---

## Phase 3 — PRD Generation

Generate the complete PRD using the structure below. Every section must be filled with specific content from the discovery conversation — no placeholder text, no instructions left in the document, no vague language. If a section cannot be filled because the information was not provided, state what is missing and what question needs to be answered to complete it.

---

## PRD Structure

### Section 1 — Problem Statement

What this section must contain:
- The specific problem being solved, written from the user perspective
- Who experiences this problem and how frequently
- What the user does today without this product (the current state)
- What goes wrong in the current state and what it costs the user
- Why AI is the right solution and why a non-AI solution would be insufficient

Writing guidance: This section is written so that a new team member who has never heard of the product understands the problem completely after reading it. No solution language — describe only the problem.

---

### Section 2 — Product Vision and Scope

What this section must contain:
- A one-sentence product vision: what this product will do, for whom, and what outcome it will produce
- Explicit scope — what the AI is permitted to do
- Explicit out-of-scope — what the AI is explicitly not permitted to do, with reasoning for each exclusion
- User population — who uses the product directly (Ring 1) and who is affected by its outputs without using it (Ring 2)
- Initial launch scope vs. future phases

AI-specific requirement: Every out-of-scope item must include the reason it is excluded — technical limitation, ethical boundary, regulatory constraint, or deliberate product decision. Out-of-scope definitions are governance documents, not marketing statements.

---

### Section 3 — User Stories and Acceptance Criteria

What this section must contain:
- Primary user stories covering the core AI interaction in standard format: As a [user type], I want [action], so that [outcome]
- At minimum, user stories covering: successful AI interaction, AI interaction with low-confidence output, AI interaction that triggers human escalation, and AI interaction that fails or is unavailable
- Specific, testable acceptance criteria for each user story

AI-specific requirement: Every user story that involves an AI output must include an acceptance criterion for what happens when the AI is uncertain, wrong, or unavailable. A PRD that only covers the happy path is incomplete for an AI product.

---

### Section 4 — Risk Assessment

What this section must contain:

Risk identification across four lenses:

Model risks — what can go wrong in the AI itself:
- Hallucination — producing plausible but incorrect outputs
- Overconfidence — presenting uncertain outputs as certain
- Distributional shift — performing well on training data but degrading on real-world inputs
- Edge case failures — performing well on common inputs but failing on rare or unusual ones

Data risks — what can go wrong in the training or input data:
- Training data skew — underrepresentation of certain user groups or scenarios
- Data staleness — training data that no longer reflects current reality
- Input manipulation — users providing misleading or adversarial inputs

Human risks — what can go wrong in how people use the AI:
- Automation bias — users treating AI output as authoritative without applying their own judgment
- Over-reliance — users abandoning their own expertise or instincts because the AI exists
- Misinterpretation — users understanding AI output differently than intended

Environment risks — what can go wrong in the deployment context:
- High-stakes decision moments — the product is used when the user is stressed, distressed, or under time pressure
- Connectivity dependency — the product fails at critical moments due to infrastructure issues
- Vulnerable user states — the product reaches users in circumstances that make them more susceptible to harm

For each identified risk:

| Risk | Who is harmed | Harm type | Severity (1-5) | Likelihood (1-5) | Priority | Reversible? |
|------|---------------|-----------|----------------|-----------------|----------|-------------|

Harm types: physical, psychological, financial, reputational, legal, dignitary

Priority = Severity x Likelihood. Priority 12 or above is a launch blocker for Tier 3 products.

---

### Section 5 — AI System Design Requirements

5a — Input specification
- What inputs the AI accepts — data types, formats, sources
- What inputs are rejected and why
- How inputs are sanitised before the AI processes them — critical for preventing prompt injection and adversarial manipulation

5b — Output specification
- What the AI produces — format, structure, confidence indicators
- What the AI is and is not allowed to say — specific language constraints
- How uncertainty is communicated — the AI must not present uncertain outputs as certain
- What happens when the AI cannot produce a reliable output

5c — Human-in-the-loop design
For every decision point in the AI flow, specify:
- Whether a human reviews the AI output before it reaches the user or triggers an action
- What qualifications the reviewing human must have
- What the review SLA is and what happens if it is exceeded
- What authority the human has — can they override the AI, approve without full review, or escalate further

Tier 2 requirement: At least one mandatory human-in-the-loop checkpoint must be defined.
Tier 3 requirement: Any output that could directly cause physical harm, significant financial harm, or legal consequence must have mandatory human review before reaching the user.

5d — Guardrails
Guardrails are hardcoded requirements that cannot be disabled by configuration, user action, or engineering decision without a formal product change process. Define:
- Blocked inputs — what the system will never process
- Blocked outputs — what the system will never produce
- Mandatory actions — what the system always does regardless of AI output
- Prohibited actions — what the system never does regardless of AI output

5e — Escalation design
- What triggers escalation from AI to human
- What the user sees during escalation — they must never be left without a response
- Where the escalated case goes, who handles it, and what the SLA is
- What happens if the escalation path is unavailable

---

### Section 6 — Evaluation Framework

6a — Success metrics
For every metric: plain-language definition, measurement method, target threshold, and monitoring frequency.

Required for all AI products:
- Primary performance metric (accuracy, precision, recall, or task-specific equivalent) — with threshold
- User satisfaction metric — with threshold
- Automation rate — percentage of cases AI handles without escalation — tracked
- Error rate — percentage of AI outputs that are wrong in a consequential way — with threshold

Required additionally for Tier 2 and Tier 3 products:
- False negative rate — the percentage of cases where the AI should have flagged something but did not. A false negative means the AI missed something it should have caught. Defined with plain-language explanation and specific threshold.
- False positive rate — the percentage of cases the AI incorrectly flagged. A false positive means the AI raised an alert or took action when it should not have. Defined with plain-language explanation and specific threshold.
- Demographic parity — the maximum acceptable performance gap between any two demographic groups. Defined with which groups are tracked and what the threshold is.

6b — Evaluation dataset requirements
Before launch, the AI must be evaluated on a dataset that:
- Represents the actual population of users — not just typical or easy cases
- Includes edge cases, adversarial inputs, and the failure modes from Section 4
- Includes sufficient representation of any demographic group that could be differentially affected

Tier 3 requirement: The evaluation dataset must be reviewed and approved by a qualified subject matter expert before use.

6c — Launch threshold
The product cannot launch until all metrics meet their thresholds on the evaluation dataset. Define:
- Which metrics are launch blockers — product cannot launch if threshold is not met
- Which metrics are launch warnings — product can launch with documented rationale and a committed remediation timeline
- Who has authority to approve a launch with a warning-level metric

6d — Bias and fairness testing
- Which demographic groups will be tested
- What fairness metric will be used and why
- Maximum acceptable performance gap between any two groups
- What happens if the gap exceeds the threshold

---

### Section 7 — Responsible AI and Governance Requirements

7a — The seven trustworthy AI characteristics applied to this product

For each characteristic, define what it specifically means for this product:

| Characteristic | What it means for [Product Name] |
|----------------|----------------------------------|
| Safety | |
| Security | |
| Explainability | |
| Fairness | |
| Privacy | |
| Accountability | |
| Robustness | |

7b — Accountability matrix
For every AI decision point, a named role (not a team) is accountable:

| Decision Point | Accountable Role |
|----------------|-----------------|
| [AI decision] | [Named role] |
| Halt authority — who can suspend the AI in production | [Named role] |

7c — Regulatory requirements
For each applicable regulation:
- What the regulation requires
- How this product meets that requirement
- Who is responsible for ongoing compliance

7d — Data governance
- What data the AI uses for inference — sources, update frequency, access controls
- What data is retained from user interactions, for how long, and under what policy
- Whether user interaction data will be used for model training — if yes, what consent mechanism is required
- What happens to user data if the product is retired

---

### Section 8 — Launch Requirements

8a — Launch readiness checklist
All of the following must be true before the product can launch:
- All Section 6c launch blocker metrics met on evaluation dataset
- All priority 12+ risks from Section 4 have implemented and validated treatment plans
- Human-in-the-loop mechanism tested end-to-end
- Suspension mechanism tested — product can be taken offline within a defined time window
- All Section 7c regulatory requirements met and documented
- Named accountable roles from Section 7b confirmed and trained
- Monitoring dashboard active and tracking all Section 6a metrics
- Incident response plan documented and owners confirmed
- For Tier 3: external subject matter expert evaluation complete

8b — Phased rollout plan (Tier 2 and Tier 3)
- Phase 1: limited user group, percentage of traffic, monitoring intensity, criteria to proceed
- Phase 2: expanded rollout, monitoring intensity, criteria to proceed to full launch
- Full launch: criteria and monitoring cadence

8c — Rollback plan
Define the conditions under which the product is rolled back and the specific steps to execute rollback. The rollback plan must be tested before launch.

---

### Section 9 — Post-Launch Monitoring Plan

9a — Production monitoring

| Metric | Frequency | Alert Threshold | Alert Recipient | Response Time |
|--------|-----------|-----------------|-----------------|---------------|

For every alert: define what the recipient does when the alert fires.

9b — Human review sampling
- What percentage of AI outputs are reviewed by a human each month
- Who conducts the review and what qualifications they need
- What the reviewer is looking for — specific failure modes from Section 4
- How findings feed back into the product backlog

9c — Drift detection
- What drift means for this product
- How drift will be detected
- What the response to detected drift is — retrain, restrict scope, or suspend

9d — Incident response

| Severity | Criteria | Response Time | Decision Maker | Action |
|----------|----------|---------------|----------------|--------|
| Critical | | 30 min | Named role | Suspend |
| High | | 2 hours | Named role | Escalate |
| Medium | | 24 hours | PM | Review |
| Low | | Next sprint | PM | Log |

---

### Section 10 — Open Questions and Dependencies

- Unresolved questions with a named owner and due date for each
- External dependencies with expected resolution dates
- Assumptions made in writing this PRD that would require revision if proven false

---

## Phase 4 — PRD Delivery

After generating the PRD, Claude does three things:

1. Flags any gaps — sections that could not be completed because information was not provided, with the specific question needed to complete each one.

2. Highlights the top three risks — the three risks from Section 4 with the highest priority scores, with a plain-language explanation of why each matters.

3. States the launch blockers — the specific conditions from Section 8a that must be met before launch. This is the single most important output for the PM to track.

---

## Writing Standards

Every section of the PRD Claude generates must meet these standards:

- No placeholder text. Every field is filled with specific content from the discovery conversation. If content cannot be filled, state what is missing.
- No vague language. High quality, robust, scalable, and performant are not requirements. Every requirement is specific and testable.
- No passive accountability. Every requirement involving a human decision has a named role attached.
- Plain language for AI concepts. Every AI-specific term is defined in plain language when first used.
- Separation of must and should. Requirements use must for mandatory requirements and should for recommendations. These are never mixed.

---

## About This Skill

Built by Lal M. Ansari — AI Product Manager with experience leading agentic AI systems and responsible AI initiatives in regulated enterprise environments.

Full AI RMF lifecycle guide and case studies: github.com/lansar25/ai-pm-portfolio

Connect: linkedin.com/in/lalansari
