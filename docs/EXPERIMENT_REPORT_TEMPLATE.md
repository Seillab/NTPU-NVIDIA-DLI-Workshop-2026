# NTPU · Student Experiment Report
Complete privately; omit names/student IDs from public GitHub. Use instructor's naming/submission instructions. No fabricated values; mark unavailable or not applicable.
## 1. Problem and learning objective
- Task, chosen notebook, practical application:
- Hypothesis / comparison:
## 2. Dataset and audit
- Dataset name/source/license; class/label schema:
- Image counts and objects per split, distribution and data quality:
- Split by subject / camera / scene / batch; leakage checks and limitations:
- Include sample labels and data visualization.
## 3. Environment and reproducibility
- Python, torch/torchvision, Ultralytics, CUDA, GPU, VRAM, platform:
- Seed, input size, notebook/repository commit, dataset version:
- Training duration and compute limitations:
## 4. Model and methods
- Architecture, pretrained or scratch, augmentation, preprocessing:
- Loss, optimizer, LR, batch, epochs, patience, checkpoint selection:
| Run | Model | Resolution | Batch | LR | Optimizer | Epochs | Seed | Controlled change |
|---|---|---|---|---|---|---|---|---|
| Baseline | | | | | | | | |
| Experiment 2 | | | | | | | | |
## 5. Results (use applicable task metrics)
| Run / split | Accuracy (classification) | P | R | F1 | Box AP50/AP50–95 | Mask AP / pose OKS AP | Latency/FPS | Notes |
|---|---|---|---|---|---|---|---|---|
| | | | | | | | | |
For tracking: manual count error, ID switches with annotated GT; IDF1/MOTA/HOTA only with dedicated evaluator. For anomaly detection: AUROC/AP and normal/defect error rates. Report precision/recall/F1 averaging method and confusion matrix interpretation. Embed loss/metric curves, per-class results, confusion matrix, error examples, and screenshots. Do not present validation as independent test.
## 6. Inference and deployment
- Source image/video, prediction example and limitations:
- Export format, precision, hardware, runtime, model size; warm-up, latency mean/P95, FPS, accuracy drift:
- If edge device unavailable, report pending rather than invent measurements.
## 7. Discussion and reflection
- Which method performed better, why? What errors remain? What trade-offs emerged?
- What skill improved? What challenge did you overcome? What would you change?
## 8. Submission checklist
- [ ] Executed notebook; actual results
- [ ] Data and experiment configuration (redacted)
- [ ] Metric tables, curves, confusion matrices and prediction examples (authorized)
- [ ] Report and exported artifacts if assigned; no public student identifiers or proprietary data
- [ ] Local backup verified; GPU stopped
