---
title: "Week 02 LiRA: ... Lit Review Gen"
---
**Paper Title:** LiRA: A Multi-Agent Framework for Reliable and Readable Literature Review Generation

**Paper Link:** https://arxiv.org/html/2510.05138v4

**Paper Number:** 912

---

## [[Research Question]]
#### RQ1
To what extent are the qualitative Systematic Literature Reviews created by LiRA similar to human-written ones compared to existing literature writing methods when all are given the same set of references?
#### RQ2
How well written are the generated articles compared to existing literature writing methods when all are given the same set of references?
#### RQ3
How well can LiRA properly use citations from the provided sources to generate qualitative Systematic Literature Reviews compared to other methods?
#### RQ4
How well can LiRA be used in real-world settings when using references returned by a scientific document retriever?




---

## [[Purpose of the LLM]]
Write a lit review. 4 agents
- Outline Drafter 
- Subsection Writer
- Reviewer
- Editor



---

## [[Evaluation Method]]
Automated comparison to a human baseline and 3 subject matter experts (SME) that compare preference this the results of the proposed technique, Auto Survey and Human Baseline.

Dataset: SciReviewGen

---

## [[Metrics]]
###### Simularity to Human-written
Similar metrics "ROUGE-L, heading soft recall (hsr), heading entity recall (her), and article entity recall (aer)."

###### Writing quality
Prometheus 2 LLM for automated 

SME preference in head-to-head comparison with all three. 

###### Citation Quality
plus for good citation, minus for bad/hallucinated or missing citations 

---

## [[Key Takeaway]]
 • To the best of our knowledge, we propose the first agentic LLM-based automated literature review writing workflow which emulates the human writing process and integrates the findings of other relevant agentic workflows.

• We explore the usage of formally defined guidelines and techniques from relevant similar fields in the agentic workflow, such as the idea of thoroughly analyzing the existing papers before beginning the writing process, establishing a crucial link between theory and application.

• We establish several state-of-the-art baseline results for the automated literature review writing task across multiple settings, comparing between existing systems when using the same LLM type throughout.




---

## [[Ethical Issues]]
N/A



---

## [[Reflection]]
Could this just be a Claude skill?


