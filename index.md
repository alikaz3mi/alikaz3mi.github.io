---
layout: default
title: Home
description: Researcher in Biomedical AI, Computational Neuroscience & Data Science — seeking a funded PhD.
---

I work at the intersection of biomedical engineering, computational neuroscience, and data science. I hold an M.Sc. in biomedical engineering (GPA 18.04/20) with a thesis on diffusion-tensor modeling of brain development, and five years of experience building machine learning systems in industry. I am looking for a funded PhD — in biomedical AI, neural-signal and medical-image analysis, or applied machine learning more broadly. What ties my work together is how I do it: I test ideas with controlled experiments and defend the results with numbers.

For the longer version, see my [**Research Statement**](/research/).

## Research Interests

- **Computational neuroscience & neural-signal analysis** — deep learning for EEG and electrophysiology (spike sorting, decoding, brain–computer interfaces); building on my M.Sc. work in neural development.
- **Medical imaging & biomedical data science** — diffusion-tensor and deep-learning methods for medical images and clinical signals; my thesis modeled neonatal brain pathways with DTI.
- **Machine learning & LLMs** — efficient inference and fine-tuning, retrieval-augmented and agentic systems, reliability and hallucination reduction.
- **Trustworthy & resource-efficient AI** — methods robust under cost, latency, and data constraints, which matters most in clinical and edge settings.

## Research

### Mind2Text — EEG decoding with LLMs

Symbolic tokenization of EEG signals with LoRA-fine-tuned LLMs for cognitive-state classification. A preliminary within-subject pilot reached **78.2% accuracy** over CNN and SVM baselines; the result is not yet reproduced in the public repository, and a cross-subject evaluation is in progress. An active research line I want to extend in a PhD. [Code on GitHub](https://github.com/alikaz3mi/mind2text).

### M.Sc. Thesis — Diffusion-tensor modeling of brain development

*Modeling of Human Brain Perisylvian Pathways Development with Diffusion Tensor Imaging.* Characterized microstructural development of neonatal language pathways; a paper from this work is in progress (Kazemi, Abrishami Moghaddam, Namiranian).

## Selected Applied Work

The engineering record behind the research — model development, evaluation, and reproducible infrastructure.

### ParsChat — LLM agent platform

Graph-based LLM agent system (LangGraph) handling 20,000+ daily messages; structured QWEN vs. OSS/API model evaluation deployed via vLLM; zero-hallucination processing of knowledge bases up to 10M characters; per-user inference cost cut 96% ($2.50 → $0.10). [Live](https://chat.parstechai.com).

### DastYar — Video analytics and OCR

Optimized video-analytics models (GPU latency 200 → 40 ms, ≈1,000 fps) for real-time CPU and edge (Jetson) inference; reduced OCR word-error rate from 20% to 3%.

### DIPAL — Drone photogrammetry backend

AWS backend automating SfM/MVS pipelines for an open-source photogrammetry toolkit (Sensifai BV, SPADE Open Call #2). [Sensifai](https://sensifai.com).

See the full list on the [Research & Projects page](/projects/).

## What I bring to a research group

- A research record: M.Sc. thesis in computational neuroscience, a paper in progress, and an independent EEG-decoding project.
- The ability to **build the experimental infrastructure others publish on** — training pipelines, evaluation harnesses, model serving.
- Depth in PyTorch/TensorFlow, transformers, LoRA, RAG, and the full MLOps stack, with reproducible, test-driven code.
- TOEFL iBT 105/120; comfortable working and publishing in English.

## Contact

[Email](mailto:alikazemi@ieee.org) · [LinkedIn](https://www.linkedin.com/in/ali-kazemi-199510/) · [GitHub](https://github.com/alikaz3mi)
