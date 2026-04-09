---
title: "Week 02 LiRA: ... Lit Review Gen"
---
**Paper Title:** LiRA: A Multi-Agent Framework for Reliable and Readable Literature Review Generation

**Paper Link:** https://arxiv.org/html/2510.05138v4

**Paper Number:** 912

---

## [[Research Question]]
**RQ1:** To what extent are the qualitative Systematic Literature Reviews created by LiRA similar to human-written ones compared to existing literature writing methods when all are given the same set of references?

**RQ2:** How well written are the generated articles compared to existing literature writing methods when all are given the same set of references?

**RQ3:** How well can LiRA properly use citations from the provided sources to generate qualitative Systematic Literature Reviews compared to other methods?

**RQ4:** How well can LiRA be used in real-world settings when using references returned by a scientific document retriever?

---

## [[Purpose of the LLM]]
Automated literature review writing via a multi-agent framework (built on LangGraph). Four specialized agents:
- **Outline Drafter** — Generates candidate outlines from reference abstracts, combines into unified structure with section descriptions and suggested papers
- **Subsection Writer** — Writes each section in parallel using FAISS-retrieved relevant references, ~1,000 words per subsection
- **Reviewer** — Evaluates intermediate outputs against systematic review guidelines, triggers regeneration (up to 3 rounds) if quality thresholds fail
- **Editor** — Refines full draft for style, transitions, fluency, and cohesion without altering factual content

---

## [[Evaluation Method]]
Benchmarking against baselines (Direct Prompting, MASS-Survey, AutoSurvey) — all using gpt-4o-mini for fair comparison. Also human evaluation by 3 SMEs comparing preference between LiRA, AutoSurvey, and human-written reviews.

**Datasets:** SciReviewGen (10,000 CS review articles, 125 sampled) and ScienceDirect (125 expert-written reviews across 23 subject areas).

Additional experiments: different reviewer model (gemma3:4b), retrieval-based references instead of gold references, and ablations (removing editor, adding researcher agent).

---

## [[Metrics]]
**Similarity to Human-Written:**
ROUGE-L, heading soft recall (HSR), heading entity recall (HER), article entity recall (AER)

**Writing Quality:**
Coverage, Structure, and Relevance (each scored 1–5) — evaluated automatically via Prometheus 2 LLM and by SME preference in head-to-head comparisons

**Citation Quality:**
Citation Quality F1-Score (CQF1) — balances citation precision (penalizing hallucinated/irrelevant citations) and citation recall (capturing missing citations), using gpt-4o-mini for natural language inference on claim-reference pairs

---

## [[Key Takeaway]]
- LiRA achieves the highest ROUGE-L scores on both datasets and the best overall writing quality (4.13 on SciReviewGen), with a clear advantage in structural coherence over AutoSurvey (Structure: 3.38 vs 2.30)
- Best citation quality (CQF1: 0.76 on SciReviewGen, 0.73 on ScienceDirect), substantially outperforming AutoSurvey (0.63, 0.55), attributed to citation-grounded generation
- SMEs favored LiRA over human-written reviews for broader and more balanced coverage
- Swapping the reviewer model (gemma3:4b) had minimal impact, suggesting robustness to reviewer choice
- Using retrieved references (instead of gold) only slightly reduced 2 metrics, indicating real-world viability
- Removing the editor had small negative impact; adding a researcher agent decreased performance (abstracts already sufficiently informative)

---

## [[Ethical Issues]]
- **Irreproducibility** — gpt-4o-mini is not seedable, making exact replication impossible
- **Hallucination** — acknowledged as a main barrier to trustworthy automated writing; citation grounding mitigates but doesn't eliminate
- **Self-bias amplification** — LLM reviewer may favor LLM-generated content; tested with alternate model but authors note bias extent can't be fully measured with current metrics
- **Proprietary data** — ScienceDirect dataset is internal, limiting external reproducibility

---

## [[Reflection]]
Could this just be a Claude skill?


