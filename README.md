# Provenance Guard

A backend API system for classifying whether submitted creative writing is human-authored or AI-generated. Built for creative sharing platforms that want to surface attribution transparency to readers while giving creators a fair path to contest misclassifications.

---

## Architecture Overview

A submitted piece of text travels through the following path:

1. **POST /submit** receives `text` and `creator_id`
2. **Signal 1 — Groq LLM** sends the text to `llama-3.3-70b-versatile` with a structured prompt, returning a score from 0.0 (confident human) to 1.0 (confident AI) plus a reasoning string
3. **Signal 2 — Stylometric heuristics** computes sentence length variance and type-token ratio in pure Python, returning a score on the same 0–1 scale
4. **Confidence scorer** combines both signals: `confidence = (llm_score × 0.65) + (stylo_score × 0.35)`
5. **Attribution logic** maps the score to one of three bands: `likely_ai` (≥0.72), `uncertain` (0.43–0.71), `likely_human` (≤0.42)
6. **Label generator** produces plain-language text for the appropriate band
7. **Audit logger** writes a structured JSON entry to `audit_log.json`
8. The endpoint returns `content_id`, `attribution`, `confidence`, `label`, and both signal scores

For appeals: **POST /appeal** receives a `content_id` and `creator_reasoning`, updates the matching log entry's status to `under_review`, and records the reasoning and timestamp.

```
POST /submit (text, creator_id)
    ├──► Groq LLM signal          → llm_score (0.0–1.0)
    ├──► Stylometric heuristics   → stylo_score (0.0–1.0)
    ├──► Confidence scorer        → combined score
    ├──► Label generator          → transparency label text
    ├──► Audit logger             → audit_log.json entry
    └──► JSON response

POST /appeal (content_id, creator_reasoning)
    ├──► Load entry by content_id
    ├──► Update status → "under_review"
    ├──► Log appeal_reasoning + appeal_timestamp
    └──► JSON confirmation

GET /log → returns all audit log entries
```

---

## Detection Signals

### Signal 1: Groq LLM Classification

**What it measures:** Semantic and stylistic coherence holistically — whether the writing "reads" like AI output (structured, balanced, formally phrased) or like human writing (irregular, personal, idiosyncratic).

**Why it differs between human and AI:** LLMs trained on large corpora produce text that tends toward formal register, balanced sentence structure, and generic phrasing. Human writing, especially informal writing, contains false starts, strong opinions, personal reference, and tonal variation that LLMs rarely reproduce without prompting.

**Output:** Float 0.0–1.0, parsed from a JSON response. The model is prompted to return only `{"score": float, "reasoning": string}` with temperature 0.1 to reduce variability.

**What it misses:** Lightly edited AI output where a human has introduced irregularities. Formal human writing (academic papers, legal documents) that resembles AI in register. Very short texts give the model too little to assess.

---

### Signal 2: Stylometric Heuristics

**What it measures:** Two statistical properties of writing style:
- **Sentence length variance** — AI text tends to produce uniformly medium-length sentences; human writing varies more (some short, some long)
- **Type-token ratio (TTR)** — the ratio of unique words to total words, used as a rough proxy for vocabulary diversity

**Why it differs between human and AI:** AI models optimize for coherence and readability, which produces consistent sentence rhythm. Human writers naturally vary sentence length based on emphasis, breath, and thought structure. A standard deviation of sentence lengths below ~4 words is a weak signal of AI generation.

**Output:** Float 0.0–1.0. Sentence variance is normalized and inverted (high variance = low AI score). TTR is mapped to a score based on whether it falls in the AI "comfort zone" (0.50–0.82). Sub-metrics combined 65/35.

**What it misses:** Formal human writing has naturally low sentence variance. Very short texts (fewer than 3 sentences) produce unreliable variance calculations. The TTR signal is weak on its own — it serves mainly as a corrective on the variance signal.

---

## Confidence Scoring

Combined score formula: `confidence = (llm_score × 0.65) + (stylo_score × 0.35)`

The LLM signal is weighted more heavily because it captures higher-level semantic patterns. The stylometric signal adds structural grounding that corrects cases where the LLM is misled by formal-sounding human text.

**Threshold bands:**

| Score | Attribution | Label variant |
|---|---|---|
| ≥ 0.72 | `likely_ai` | ⚠️ AI-Generated Content Detected |
| 0.43–0.71 | `uncertain` | 🔍 Origin Unclear |
| ≤ 0.42 | `likely_human` | ✅ Human-Written Content |

The uncertain band is intentionally wide (nearly 30 points) to reflect that false positives — labeling a human's work as AI — are worse than false negatives on a creative writing platform.

**Validation — two example submissions with noticeably different scores:**

High-confidence case (clearly AI-generated text):
```
Text: "Artificial intelligence represents a transformative paradigm shift..."
llm_score: 0.80  |  stylo_score: 0.2958  |  confidence: 0.6235  |  attribution: uncertain
```

Low-confidence case (clearly human-written text):
```
Text: "ok so i finally tried that new ramen place downtown and honestly?..."
llm_score: 0.21  |  stylo_score: 0.1951  |  confidence: 0.2048  |  attribution: likely_human
```

The 0.42 gap between these two scores (0.6235 vs 0.2048) confirms the scoring produces meaningful variation across the range. The AI sample landing in "uncertain" rather than "likely_ai" reflects the stylometric signal pulling it down — the text has high vocabulary diversity (TTR 0.88) which reads as human-like structurally, even though the LLM found it semantically AI-like. This is the conservative behavior working as intended.

---

## Transparency Label Variants

All three variants are produced by `get_label()` in `app.py` based on the confidence score.

**High-confidence AI (confidence ≥ 0.72):**
```
⚠️ AI-Generated Content Detected
Our system has analyzed this submission and found strong indicators that this content
was generated by an AI writing tool (confidence: {N}%). This does not prevent
publishing, but this label will be shown to readers. If you wrote this yourself,
you can submit an appeal below.
```

**Uncertain origin (0.43 < confidence < 0.72):**
```
🔍 Origin Unclear
Our system found mixed signals about whether this content was written by a person
or generated by AI (confidence: {N}%). No action is required. This note may be
shown to readers. If you feel this is inaccurate, you can submit an appeal.
```

**High-confidence human (confidence ≤ 0.42):**
```
✅ Human-Written Content
Our system found strong indicators that this content was written by a person
(confidence: {N}%). No action is required.
```

The label for human-written content is intentionally shorter and contains no call to action — the goal is to reassure without creating unnecessary friction for creators whose work was correctly identified.

---

## Rate Limiting

**Limits applied to POST /submit:** 10 requests per minute, 100 requests per day (per IP address).

**Reasoning:** A legitimate creator submitting their own work might submit a handful of pieces in a session — 10/minute is generous for normal use while blocking scripted flooding. The 100/day cap prevents an adversary from running large-scale probing to reverse-engineer the detection thresholds. Both limits use in-memory storage via Flask-Limiter's `memory://` backend.

**Rate limit test output (12 rapid requests):**
```
Request 1:  200
Request 2:  200
Request 3:  200
Request 4:  200
Request 5:  200
Request 6:  200
Request 7:  200
Request 8:  200
Request 9:  200
Request 10: 200
Request 11: 429
Request 12: 429
```

---

## Audit Log

Every submission and appeal is written to `audit_log.json`. Each entry includes:

| Field | Description |
|---|---|
| `content_id` | UUID for this submission |
| `creator_id` | Submitted creator identifier |
| `timestamp` | UTC ISO 8601 |
| `attribution` | `likely_ai`, `uncertain`, or `likely_human` |
| `confidence` | Combined score (0.0–1.0) |
| `llm_score` | Groq signal output |
| `llm_reasoning` | Model's explanation string |
| `stylo_score` | Stylometric signal output |
| `stylo_details` | Sub-metric breakdown |
| `status` | `classified` or `under_review` |
| `appeal_reasoning` | Creator's appeal text (null if no appeal) |
| `appeal_timestamp` | UTC ISO 8601 (null if no appeal) |

Sample entries available at `GET /log`. The log contains 7+ entries from testing including submissions across all three attribution bands and one appealed entry.

---

## Appeals Workflow

Creators can contest a classification by submitting to `POST /appeal` with their `content_id` and a written explanation.

**What the system does:**
1. Looks up the original audit log entry by `content_id`
2. Updates `status` from `"classified"` to `"under_review"`
3. Records `appeal_reasoning` and `appeal_timestamp` in the entry
4. Returns a confirmation JSON with the updated status

**Example appeal (from testing):**
```json
{
  "content_id": "192da7c9-22f4-4554-8034-f2151bc30c70",
  "creator_reasoning": "I wrote this myself for a university policy brief. I am a non-native English speaker and my academic writing style may appear more formal than typical."
}
```

**Response:**
```json
{
  "content_id": "192da7c9-22f4-4554-8034-f2151bc30c70",
  "message": "Appeal received. Your submission has been marked for human review.",
  "status": "under_review"
}
```

A human reviewer seeing this entry in the log would have the original scores, LLM reasoning, and the creator's explanation — enough to make a judgment without re-running the pipeline. Automated re-classification is not implemented.

---

## Known Limitations

**Formal human writing produces false positives.** Academic papers, legal briefs, and technical reports written by humans have low sentence-length variance and structured vocabulary — exactly the properties both signals associate with AI. The current system has no way to distinguish "formal human" from "AI" in this register. The wide uncertain band and appeals workflow are the primary mitigations.

**Short texts are unreliable.** Sentence length variance is statistically meaningless with fewer than 3–4 sentences, and the LLM signal has less text to assess. Poems, haikus, and very short blog posts will produce near-random stylometric scores. The system surfaces a warning when text is under 50 words, but does not refuse to classify.

**Non-native English speakers face equity risk.** Grammatical patterns that diverge from standard English may be flagged as AI-like by the LLM signal, since the model was trained primarily on standard English text and may find non-standard patterns "unexpected." This is a real equity concern with no clean technical fix at the signal level — it is a known blind spot.

---

## Spec Reflection

**One way the spec helped:** Designing the three label variants in `planning.md` before writing any code made the `get_label()` function trivial to implement — the text was already written, so the function was just a lookup. Without that pre-work, label design decisions would have been made under pressure during implementation.

**One way implementation diverged from the spec:** The planning document assumed the clearly AI-generated test text would score `likely_ai` (≥0.72). In practice it landed in `uncertain` (0.62) because the stylometric signal found high vocabulary diversity in the text and pulled the combined score down. This revealed that the 65/35 weighting gives the stylometric signal more corrective power than anticipated — which is actually the right behavior for avoiding false positives, but it means the `likely_ai` band may be harder to reach than the spec implied. A real deployment would need a calibration pass with labeled examples to tune the thresholds.

---

## AI Usage

**Instance 1 — Flask app skeleton and Groq signal function:** I provided the detection signals section of `planning.md` and the architecture diagram and asked for a Flask skeleton with a `POST /submit` stub and a Groq signal function returning structured JSON. The generated function used a `try/except` that silently swallowed errors and returned 0.5 — I revised it to print the error so failures are visible during development.

**Instance 2 — Stylometric heuristics function:** I provided the Signal 2 spec section (sentence length variance + TTR) and asked for a standalone function tested before integration. The generated TTR logic used a simple linear scale that didn't reflect the "AI comfort zone" insight from the spec. I revised it to use the bracket-based scoring (high TTR → human-like, mid TTR → weakly AI-like) described in planning.md, which better matched the design intent.