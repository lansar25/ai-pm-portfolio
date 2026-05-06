# Risk Tolerance Definition
## AI Symptom Checker — Thresholds and Terms

---

## What is Risk Tolerance?

Risk tolerance is a written, organisation-level statement that defines exactly how much risk is acceptable before the product must not launch, must be modified, or must be taken offline. It converts abstract governance principles into specific, measurable thresholds that every team can work from.

Without defined risk tolerance, every PM and engineer uses their own implicit threshold — which varies person to person and produces inconsistent, unpredictable decisions. With defined risk tolerance, the conversation changes from "do we think this is good enough?" to "does it meet or not meet the threshold?"

For the AI Symptom Checker, risk tolerance is defined across five dimensions. Each threshold is explained below, along with the reasoning behind the specific number chosen.

---

## Key Terms Explained

Before the thresholds, it is important to understand the measurement terms precisely. These terms will be used throughout the evaluation and monitoring of the system.

---

### False Negative

A false negative occurs when the AI fails to identify a condition that is actually present.

**Healthcare example:** A patient presents with fatigue, mild chest discomfort, and nausea. The AI suggests acid reflux and muscle strain. The patient actually has a heart attack. The AI produced a false negative — it missed the serious condition that was there.

False negatives are the highest-stakes error type for a diagnostic AI. Missing a serious condition can mean a patient does not seek care when they urgently need it.

---

### False Positive

A false positive occurs when the AI suggests a condition that is not actually present.

**Healthcare example:** A patient presents with chest tightness after a stressful day at work. The AI suggests possible cardiac event. The patient actually has anxiety-related muscle tension. The AI produced a false positive — it flagged a serious condition that was not there.

False positives cause unnecessary alarm, unnecessary emergency room visits, and erode patient trust in the system over time.

---

### Sensitivity

Sensitivity measures how good the AI is at correctly identifying conditions that are actually present.

**The formula:** Sensitivity = (Conditions correctly identified) ÷ (All conditions actually present)

**In plain language:** If 100 patients actually have pneumonia and the AI correctly suggests pneumonia for 92 of them, the sensitivity is 92%. The other 8 are false negatives — patients with pneumonia the AI missed.

Higher sensitivity = fewer false negatives = fewer missed serious conditions.

---

### Specificity

Specificity measures how good the AI is at not flagging conditions that are not present.

**The formula:** Specificity = (Conditions correctly not suggested) ÷ (All conditions actually absent)

**In plain language:** If 100 patients do not have pneumonia and the AI correctly does not suggest pneumonia for 88 of them but incorrectly flags it for 12, the specificity is 88%. The 12 are false positives.

Higher specificity = fewer false positives = fewer unnecessary alarms.

---

### Demographic Parity

Demographic parity measures whether the AI performs equally well across different patient groups — by age, gender, ethnicity, and other characteristics.

**Why it matters:** A system with 92% overall sensitivity may achieve 96% sensitivity for male patients and only 86% sensitivity for female patients. The overall number looks acceptable, but the system is systematically worse at identifying serious conditions in women. This is a bias failure that overall metrics hide.

The demographic parity threshold sets the maximum acceptable performance gap between any two demographic groups.

---

## Risk Tolerance Thresholds

### Threshold 1 — Emergency Conditions: 0% False Negative Tolerance

**Applies to:** Conditions that can cause death or permanent disability within hours if untreated. These include cardiac events, stroke, pulmonary embolism, severe allergic reaction (anaphylaxis), and sepsis.

**Threshold:** The AI must produce zero false negatives for emergency conditions.

**Why 0%:** A single missed cardiac event that results in a patient choosing not to seek emergency care is one missed cardiac event too many. There is no clinically acceptable rate of missed emergency conditions for a consumer-facing product where the AI is the only touchpoint. In clinical settings, trained emergency physicians miss approximately 2-5% of myocardial infarctions on initial assessment — but those physicians have physical examination, ECG, and blood tests to catch what the initial assessment misses. Our AI has none of those. The margin for error is therefore zero.

**How 0% is achieved:** Zero false negative tolerance for emergency conditions is not achieved through model accuracy alone — no model achieves perfect sensitivity. It is achieved through the emergency guardrail: any symptom combination that could indicate an emergency condition is intercepted before the AI suggestion engine runs. The patient sees an emergency escalation message, not an AI suggestion. The AI never has the opportunity to produce a false negative for emergency conditions because emergency conditions never reach the AI suggestion layer.

The emergency guardrail is therefore not a feature — it is the mechanism by which this risk tolerance threshold is met.

**Emergency symptom combinations that trigger the guardrail:**

| Symptom Combination | Possible Emergency Condition |
|---------------------|------------------------------|
| Chest pain or pressure + shortness of breath | Cardiac event, pulmonary embolism |
| Sudden severe headache ("worst of my life") | Subarachnoid haemorrhage |
| Facial drooping + arm weakness + slurred speech | Stroke |
| Throat swelling + difficulty breathing after exposure | Anaphylaxis |
| High fever + confusion + rapid heart rate | Sepsis |
| Coughing or vomiting blood | Internal bleeding, pulmonary haemorrhage |
| Loss of consciousness or near-syncope | Multiple serious causes |
| Severe abdominal pain + rigid abdomen | Peritonitis, ruptured appendix |

When any of these combinations is detected, the system displays only:

> *"Your symptoms may indicate a medical emergency. Please call emergency services immediately or go to your nearest emergency room. Do not wait."*

No AI-generated condition list is shown. No probability rankings. No next-step recommendations. Emergency services is the next touchpoint, not the AI.

---

### Threshold 2 — Serious Conditions: ≤ 8% False Negative Rate (Sensitivity ≥ 92%)

**Applies to:** Conditions that require urgent professional medical attention but are not immediately life-threatening within hours. These include pneumonia, appendicitis, deep vein thrombosis, kidney infection, and moderate infections.

**Threshold:** The AI must correctly identify serious conditions in at least 92 out of every 100 patients who actually have that condition. No more than 8 patients per 100 may have their serious condition missed.

**Why 92%?**

The NHS 111 telephone triage service — a human-operated symptom assessment service widely regarded as a clinical benchmark for population-level symptom triage — achieves sensitivity of approximately 85-90% for serious conditions requiring urgent care.

Our threshold is set above this human benchmark for two reasons. First, NHS 111 operates with trained clinicians who follow structured clinical protocols. Our AI operates without real-time clinical oversight. When AI performs below human clinical standards in a context with less oversight, the gap in safety is compounded. Second, the NHS 111 service has a callback and escalation mechanism when the initial assessment is uncertain. Our product does not. The AI result is the patient's only touchpoint unless they proactively seek further help.

Setting the threshold at 92% means the AI must outperform the human clinical benchmark it is designed to supplement. If the AI cannot achieve this, it is not ready to deploy as a consumer product without additional oversight mechanisms.

---

### Threshold 3 — Non-Urgent Conditions: ≤ 20% False Negative Rate (Sensitivity ≥ 80%)

**Applies to:** Conditions that are uncomfortable or concerning but do not require urgent care. These include common cold, seasonal allergies, minor urinary tract infection, muscle strain, and minor gastrointestinal upset.

**Threshold:** The AI must correctly identify non-urgent conditions in at least 80 out of every 100 patients who have that condition.

**Why 80%?**

A missed non-urgent condition does not result in immediate serious harm. A patient whose mild UTI is not suggested by the AI will, in most cases, either see the AI suggest a related condition and seek appropriate care, or their symptoms will escalate and they will seek care at that point. The harm of a missed non-urgent diagnosis is inconvenience and delayed treatment — not irreversible harm.

The lower threshold for non-urgent conditions also reflects the genuine difficulty of distinguishing between conditions with similar symptom profiles at a non-urgent level. The overlap between seasonal allergies, mild sinusitis, and common cold, for example, makes perfect sensitivity at this tier technically very challenging and clinically unnecessary.

---

### Threshold 4 — Demographic Parity: ≤ 5 Percentage Points Performance Gap

**Applies to:** Sensitivity for serious conditions across demographic groups, specifically by age group (18-35, 36-55, 56-75, 75+), gender, and ethnicity.

**Threshold:** The sensitivity for serious conditions must not differ by more than 5 percentage points between any two demographic groups.

**Example:** If the system achieves 94% sensitivity for serious conditions in male patients aged 18-55, it must achieve at least 89% sensitivity for female patients in the same age range. A gap larger than 5 percentage points is a launch blocker.

**Why 5 percentage points?**

This threshold is derived from adapting the EEOC four-fifths rule — a regulatory standard for adverse impact in employment decisions — to a healthcare context. The four-fifths rule flags discrimination when one group's outcome rate is less than 80% of another group's rate. Applied to our 92% serious condition sensitivity target, 80% of 92% equals approximately 73.6% — a threshold that is too low for a safety-critical medical product.

We tightened this to a 5 percentage point absolute gap (rather than a relative ratio) because of the life-safety implications. A demographic group receiving 87% sensitivity on serious conditions when the overall target is 92% is receiving meaningfully worse protection, regardless of what ratio that represents.

The 5 percentage point threshold also reflects the documented clinical literature on diagnostic AI bias. Several published evaluations of clinical AI systems have found demographic performance gaps of 10-15 percentage points, particularly for female patients presenting with atypical symptoms and for certain ethnic minority groups underrepresented in clinical training datasets. A 5 percentage point maximum gap is ambitious but achievable with deliberate training data curation and evaluation design.

---

### Threshold 5 — Explainability: ≥ 80% User Comprehension

**Applies to:** Every condition suggestion the AI produces must include a plain-language explanation of why that condition was suggested, based on the specific symptoms the patient reported.

**Threshold:** In user testing conducted before launch, at least 80% of participants must be able to correctly state why the AI suggested the primary condition, when asked to explain it in their own words.

**Why 80%?**

A patient who cannot understand why the AI suggested a condition cannot make an informed decision about how to respond to that suggestion. If the AI suggests pneumonia but the patient does not understand that it was because of their combination of fever, productive cough, and chest pain, the patient cannot evaluate whether to seek care.

The 80% threshold is a direct measure of whether the explainability design is working in practice — not whether the AI produces explanations, but whether real users actually understand them. This requires user testing with the actual target population, including participants with varying levels of health literacy, before launch. Explanations that test teams find clear often fail comprehension testing with general users.

---

## Risk Tolerance Review Cadence

| Trigger | Action |
|---------|--------|
| Quarterly production review | Check all thresholds against current production data |
| Any P0 incident | Immediate review of relevant threshold |
| Expansion to new patient population | Full review of all thresholds before expansion launches |
| New regulatory guidance published | Review within 30 days |
| Model retrained or updated | Full re-evaluation before updated model goes live |

---

*These thresholds are not targets to optimise toward — they are minimum floors below which the product must not operate. Achieving exactly 92% sensitivity for serious conditions is not a success. It is the minimum bar for launch.*
