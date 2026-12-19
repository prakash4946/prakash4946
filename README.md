# Hi, I'm prakash4946

Machine learning to advanced AI portfolio: 36 small, runnable projects built
from first principles (NumPy / pandas / stdlib where feasible), each with
tests, a README, and metrics from an actual run in `results.json`.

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
1. [house-price-regression](https://github.com/prakash4946/house-price-regression) — ridge regression, R² 0.909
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
