# Risk Tiering Framework
## AI Symptom Checker — Tier Classification

---

## What is Risk Tiering and Why it Matters

Not every AI product carries the same level of risk. A music recommendation algorithm and a medical diagnostic tool are both AI products — but they operate in completely different risk environments.

Risk tiering is the process of classifying an AI product into a risk category before any design or build work begins. The tier assigned determines how much scrutiny is applied at every subsequent stage — how rigorous the evaluation must be, how many external reviewers are required, what governance approvals are needed before launch, and how tightly the product is monitored in production.

Getting the tier wrong in either direction is costly. Assigning too low a tier means governance gaps that surface as real-world harms. Assigning too high a tier wastes resources on unnecessary scrutiny for a low-stakes product.

For the AI Symptom Checker, the tier was assessed across seven factors. Each factor was rated on a scale of 1 to 3 and the evidence for each rating is documented below.

---

## The Seven Assessment Factors

### Factor 1 — Influence on Consequential Decisions

**The question:** Does the AI's output directly influence a decision that has significant consequences for the user or others?

**Assessment for the AI Symptom Checker:**

The AI's output — a ranked list of possible conditions and recommended next steps — directly determines whether a patient seeks emergency care, schedules a GP appointment, or treats themselves at home. This is a consequential decision in the fullest sense. Acting on a wrong suggestion could result in a patient with a cardiac event deciding to rest at home, or a patient with a minor strain attending an emergency room unnecessarily.

Unlike a product recommendation engine where a wrong suggestion costs the user a minor inconvenience, a wrong suggestion here costs a patient their health or life.

**Rating: 3 — Direct influence on life-affecting decisions**

---

### Factor 2 — Reversibility of Harm

**The question:** If the AI produces a wrong output, can the harm it causes be undone?

**Assessment for the AI Symptom Checker:**

A false negative — where the AI fails to suggest a serious condition that is actually present — may result in a patient not seeking emergency care. If that patient has a heart attack, stroke, or pulmonary embolism, the consequences of delayed care can be permanent disability or death. These are irreversible harms.

Even a false positive — where the AI suggests a serious condition that is not present — causes psychological harm (health anxiety, unnecessary panic) that is difficult to fully reverse, and economic harm from unnecessary medical visits.

**Rating: 3 — Potential for irreversible harm**

---

### Factor 3 — Vulnerability of the Affected Population

**The question:** Are the people affected by this AI in a state or situation that makes them more susceptible to harm?

**Assessment for the AI Symptom Checker:**

Users of a symptom checker are, by definition, experiencing health symptoms. They are often anxious, in pain, or distressed at the moment of use. This emotional state affects how they interpret AI output — anxious users are more likely to either dismiss alarming suggestions or catastrophise mild ones.

The product will also be used by elderly patients who may have lower health literacy, patients whose first language is not English, patients with existing conditions that complicate symptom interpretation, and potentially patients in crisis situations.

**Rating: 3 — Highly vulnerable user population**

---

### Factor 4 — Human Oversight Before Consequences

**The question:** Does a qualified human review the AI's output before it causes real-world consequences?

**Assessment for the AI Symptom Checker:**

Without an explicit guardrail, the AI's suggested conditions reach the patient directly with no clinical review. The patient is the only decision-maker. There is no physician in the loop between the AI suggestion and the patient's decision to act or not act on it.

This is categorically different from a clinical decision support tool used by a physician, where the physician reviews and validates the AI output before any action is taken. In a consumer-facing symptom checker, the AI and the patient are alone.

**Rating: 3 — No clinical human oversight without explicit guardrail design**

---

### Factor 5 — Scale of Potential Harm from a Systematic Failure

**The question:** If the AI produces a systematic error — affecting all users in a certain category — how many people could be harmed?

**Assessment for the AI Symptom Checker:**

A consumer-facing symptom checker operating at scale could be used by tens of thousands of patients per day. A systematic failure — such as the AI consistently failing to suggest cardiac conditions in patients under 50, or consistently underperforming for female patients presenting with atypical heart attack symptoms — would affect every patient in that category simultaneously.

Atypical presentation of heart attacks in women is a well-documented phenomenon where female patients describe symptoms (nausea, jaw pain, fatigue) that differ from the textbook male presentation (chest pain). If the AI's training data skewed toward typical male presentations, it would systematically miss cardiac events in women — a failure affecting thousands of patients before it is detected.

**Rating: 3 — Systematic failure could harm thousands simultaneously**

---

### Factor 6 — Sensitivity of Data Handled

**The question:** What category of data does the AI system process, and what is the potential harm if that data is exposed or misused?

**Assessment for the AI Symptom Checker:**

The product processes personal health data — symptom descriptions that, in combination, can reveal diagnoses, chronic conditions, pregnancy status, mental health status, and other highly sensitive personal information. This data is protected under HIPAA in the United States and GDPR in Europe.

Health data is among the most sensitive categories of personal data because its exposure can cause discrimination in employment, insurance, and personal relationships. A breach or misuse of the health data processed by this system would cause harm beyond the original medical context.

**Rating: 3 — Highly sensitive health data, multiple regulatory obligations**

---

### Factor 7 — Regulatory Environment

**The question:** Is the product operating in a regulated domain with specific legal requirements for AI systems?

**Assessment for the AI Symptom Checker:**

The product operates under multiple overlapping regulatory frameworks:

- **HIPAA (US):** All patient health information must be handled in compliance with the Health Insurance Portability and Accountability Act. This includes data storage, transmission, access controls, and breach notification obligations.
- **FDA Software as a Medical Device (SaMD):** If the AI's output constitutes a medical claim — suggesting a diagnosis — it may qualify as a medical device under FDA regulation, triggering pre-market review and ongoing post-market surveillance requirements.
- **EU AI Act (2024):** AI systems used in healthcare are explicitly classified as high-risk under Annex III of the EU AI Act. This mandates conformity assessment, registration in the EU AI database, and ongoing technical documentation.
- **State-level health AI regulations:** Several US states have introduced or are introducing regulations specifically governing AI in healthcare settings.

**Rating: 3 — Multiple mandatory regulatory frameworks apply**

---

## Tier Classification Summary

| Factor | Rating (1-3) | Evidence |
|--------|-------------|---------|
| Influence on consequential decisions | 3 | Directly determines whether patient seeks emergency care |
| Reversibility of harm | 3 | Missed serious diagnosis can cause death or permanent disability |
| Vulnerability of affected population | 3 | Users are in health distress; includes elderly, non-English speakers, patients in crisis |
| Human oversight before consequences | 3 | No clinical review between AI output and patient action without explicit guardrail |
| Scale of potential systematic harm | 3 | Systemic failure affects thousands of patients simultaneously |
| Sensitivity of data handled | 3 | Personal health data under HIPAA and GDPR |
| Regulatory environment | 3 | FDA SaMD, HIPAA, EU AI Act (high-risk), state health AI regulations |
| **Total** | **21 / 21** | |

---

## Conclusion: Tier 3 — Highest Risk

The AI Symptom Checker scores the maximum rating across all seven assessment factors. This is not a borderline classification — it is unambiguously a Tier 3 product.

**What Tier 3 means in practice:**

- The product cannot launch without named executive sign-off on remaining risks
- An independent clinical evaluator must review the system before launch — internal team evaluation alone is insufficient
- Human-in-the-loop design is mandatory, not optional
- Monitoring must be active from day one of launch, not introduced later
- The full governance framework must be in place before a single line of code is written
- Any expansion to new populations, conditions, or geographies requires a new tier assessment for the expanded scope

**The one factor that could have changed the classification:**

If the product had been designed as a clinical decision support tool used exclusively by trained physicians — where a clinician reviews every AI output before any patient consequence — Factor 4 would have rated a 2 rather than a 3, and the overall risk profile would have been lower. This is precisely why the human-in-the-loop guardrail is a product design requirement and not an optional feature. The presence or absence of human oversight is the single design decision that most directly affects the risk tier of this product.

---

*This document is reviewed at Stage 5 of each major product expansion to confirm the tier classification remains appropriate for the expanded scope.*
