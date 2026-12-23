![prakash4946 — ML to Advanced AI](assets/banner.jpg)

# Hi, I'm Prakash 👋

### Prakash, AI Engineer — Agent Engineering & Sandbox Optimization

#### NLP · Computer Vision · LLMs & RAG · Production AI

[![GitHub](https://img.shields.io/badge/GitHub-prakash4946-181717?style=for-the-badge&logo=github)](https://github.com/prakash4946)
[![Hugging Face](https://img.shields.io/badge/Hugging%20Face-prakash4946-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)](https://huggingface.co/prakash4946)
[![Projects](https://img.shields.io/badge/Projects-36-7C3AED?style=for-the-badge)](#phase-1--ml-foundations)
[![Tests](https://img.shields.io/badge/Tests-257%20passing-22C55E?style=for-the-badge)](#how-to-run-any-project)
[![Hashnode](https://img.shields.io/badge/Hashnode-Blog-2962FF?style=for-the-badge&logo=hashnode&logoColor=white)](https://prakash4946.hashnode.dev)
[![DEV](https://img.shields.io/badge/DEV-Blog-0A0A0A?style=for-the-badge&logo=devdotto&logoColor=white)](https://dev.to/prakash4946)
[![Medium](https://img.shields.io/badge/Medium-Blog-000000?style=for-the-badge&logo=medium&logoColor=white)](https://medium.com/@prakash4946)
[![Substack](https://img.shields.io/badge/Substack-Newsletter-FF6719?style=for-the-badge&logo=substack&logoColor=white)](https://prakash4946.substack.com)

Machine learning to advanced AI portfolio: 36 small, runnable projects built
from first principles (NumPy / pandas / stdlib where feasible), each with
tests, a README, and metrics from an actual run in `results.json`.
Models and datasets live on [Hugging Face](https://huggingface.co/prakash4946);
full code lives here.

## ✍️ Writing — Agent Engineering & Sandbox Optimization

I write about agent harnesses, sandbox management, software factories, RAG, evals, and production AI — synced across all four blogs, with code here and models/datasets on Hugging Face:

- 📘 **Hashnode:** [prakash4946.hashnode.dev](https://prakash4946.hashnode.dev)
- 👩‍💻 **DEV:** [dev.to/prakash4946](https://dev.to/prakash4946)
- ✒️ **Medium:** [medium.com/@prakash4946](https://medium.com/@prakash4946)
- 📬 **Substack:** [prakash4946.substack.com](https://prakash4946.substack.com)
- 🤗 **Models & datasets:** [huggingface.co/prakash4946](https://huggingface.co/prakash4946)

Latest: [Building a Universal Software Factory](https://prakash4946.hashnode.dev/building-a-universal-software-factory-a-verifier-first-agentic-coding-harness) · [RAG Document Chatbot Lessons](https://prakash4946.hashnode.dev/rag-document-chatbot-retrieval-grounding-and-evaluation-lessons)

## ⭐ Featured projects
- 🏭 **[universal-software-factory](https://github.com/prakash4946/universal-software-factory)** — advanced agentic coding harness: spec → verified software, self-repair, guardrails, evals, traces
- 🧠 **[ai-system-design-hands-on](https://github.com/prakash4946/ai-system-design-hands-on)** — system design for AI applications, hands-on: 6 detailed use cases (RAG, inference gateway, coding-agent sandbox, recommender, fraud, support AI), capacity math, failure modes, evals + 8 runnable labs
- [rag-document-chatbot](https://github.com/prakash4946/rag-document-chatbot) — chunking, vector store, cited grounded answers
- [llm-finetuning-lora](https://github.com/prakash4946/llm-finetuning-lora) — LoRA from scratch, merge-equivalence verified
- [semantic-search-engine](https://github.com/prakash4946/semantic-search-engine) — hybrid retrieval + reranking, NDCG@10 0.922
- [mlops-pipeline](https://github.com/prakash4946/mlops-pipeline) — staged pipeline, quality gates, hashed model registry
- [recommender-system-production](https://github.com/prakash4946/recommender-system-production) — two-tower retrieval + ranking
- [ai-portfolio-capstone](https://github.com/prakash4946/ai-portfolio-capstone) — end-to-end support-ticket AI product demo

> Honesty note: demos use synthetic data, labelled as such in every repo.
> Heavy topics (transformers, detection, segmentation, LoRA, multimodal)
> implement the architecture/pipeline faithfully at demo scale and state
> what a full-scale run requires. No pretrained accuracy is claimed.

## Skills demonstrated
- ML foundations: regression, classification, boosting, clustering, forecasting, recommenders, anomaly detection, experimentation
- Deep learning: CNNs, LSTM, transformer encoder, U-Net, autoencoders, GANs, speech features
- NLP / LLM systems: NER, summarisation, QA, RAG with citations, LoRA, prompt evaluation, semantic search
- Production AI: MLOps pipelines, model serving, feature stores, drift monitoring, edge compression, RL, multimodal retrieval

## Phase 1 — ML foundations
1. house-price-regression *(private)* — ridge regression, R² 0.909
2. [customer-churn-classifier](https://github.com/prakash4946/customer-churn-classifier) — class-weighted logistic regression, ROC-AUC 0.814
3. [credit-risk-scoring](https://github.com/prakash4946/credit-risk-scoring) — boosted stumps, calibration + fairness audit, AUC 0.746
4. [sales-forecasting](https://github.com/prakash4946/sales-forecasting) — Holt-Winters vs lag ridge, MAPE 7.3%
5. [customer-segmentation](https://github.com/prakash4946/customer-segmentation) — k-means++ + PCA, silhouette k selection
6. [spam-email-classifier](https://github.com/prakash4946/spam-email-classifier) — TF-IDF + Naive Bayes, F1 0.897
7. [movie-recommender](https://github.com/prakash4946/movie-recommender) — matrix factorisation, RMSE 0.547 vs 0.925 baseline
8. [anomaly-detection](https://github.com/prakash4946/anomaly-detection) — isolation forest from scratch, F1 0.918
9. [ab-test-analysis](https://github.com/prakash4946/ab-test-analysis) — power analysis, z-test, peeking simulation

## Phase 2 — Deep learning
10. [image-classifier-cnn](https://github.com/prakash4946/image-classifier-cnn) — NumPy CNN, 80.0% vs 42.5% pixel baseline
11. [sentiment-analysis-lstm](https://github.com/prakash4946/sentiment-analysis-lstm) — LSTM-cell sequence classifier with negation handling
12. [text-classification-bert](https://github.com/prakash4946/text-classification-bert) — transformer encoder from scratch, 98.6% demo accuracy
13. [object-detection-yolo](https://github.com/prakash4946/object-detection-yolo) — YOLO-style matching, NMS, mAP evaluation
14. [image-segmentation-unet](https://github.com/prakash4946/image-segmentation-unet) — U-Net forward pass, Dice 0.999 on synthetic masks
15. [speech-emotion-recognition](https://github.com/prakash4946/speech-emotion-recognition) — MFCC-style features from scratch
16. [time-series-lstm-forecasting](https://github.com/prakash4946/time-series-lstm-forecasting) — LSTM forecaster vs baselines, honest comparison
17. [autoencoder-denoising](https://github.com/prakash4946/autoencoder-denoising) — denoising autoencoder, 86.7% MSE reduction
18. [gan-image-generation](https://github.com/prakash4946/gan-image-generation) — WGAN in NumPy, all 4 modes covered

## Phase 3 — NLP, LLMs and RAG
19. [named-entity-recognition](https://github.com/prakash4946/named-entity-recognition) — Viterbi BIO tagging, entity F1 0.906
20. [text-summarization](https://github.com/prakash4946/text-summarization) — TextRank vs centroid, ROUGE from scratch
21. [question-answering-system](https://github.com/prakash4946/question-answering-system) — BM25 + extractive span reader
22. [rag-document-chatbot](https://github.com/prakash4946/rag-document-chatbot) — chunking, vector store, cited grounded answers
23. [llm-finetuning-lora](https://github.com/prakash4946/llm-finetuning-lora) — LoRA from scratch, merge-equivalence verified
24. [prompt-engineering-eval](https://github.com/prakash4946/prompt-engineering-eval) — prompt variants, bootstrap CIs (mock model, labelled)
25. [semantic-search-engine](https://github.com/prakash4946/semantic-search-engine) — hybrid retrieval + reranking, NDCG@10 0.922
26. [ai-code-reviewer](https://github.com/prakash4946/ai-code-reviewer) — AST static analysis, F1 0.955 on labelled snippets
27. [multi-agent-research-assistant](https://github.com/prakash4946/multi-agent-research-assistant) — planner/researcher/writer with citation tracking

## Phase 4 — Advanced / production AI
28. [mlops-pipeline](https://github.com/prakash4946/mlops-pipeline) — staged pipeline, quality gates, hashed model registry
29. [model-serving-api](https://github.com/prakash4946/model-serving-api) — HTTP prediction service, measured load test
30. [feature-store-demo](https://github.com/prakash4946/feature-store-demo) — point-in-time-correct joins, zero leakage
31. [drift-monitoring](https://github.com/prakash4946/drift-monitoring) — PSI/KS drift detection, F1 0.947 on simulated windows
32. [recommender-system-production](https://github.com/prakash4946/recommender-system-production) — two-tower retrieval + ranking
33. [computer-vision-edge](https://github.com/prakash4946/computer-vision-edge) — int8 quantisation + pruning trade-offs
34. [reinforcement-learning-agent](https://github.com/prakash4946/reinforcement-learning-agent) — DQN from scratch, 100% goal rate vs 19% random
35. [multimodal-ai-app](https://github.com/prakash4946/multimodal-ai-app) — vision+text fusion, cross-modal retrieval
36. [ai-portfolio-capstone](https://github.com/prakash4946/ai-portfolio-capstone) — end-to-end support-ticket AI product demo

## How to run any project
```bash
git clone https://github.com/prakash4946/<project>.git
cd <project>
pip install -r requirements.txt
python3 train.py   # or demo.py — see each README
python3 -m unittest discover -s tests
```

Each repo's `results.json` holds the metrics from the run quoted in its
README, and limitations / scale-up requirements are stated per project.
