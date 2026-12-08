# NTPU · Deep Learning for Image Analysis — Student Start Here
**Instructor:** Dr. Haobijam Basanta, Department of Electrical Engineering, National Taipei University (SEIL).  
**TA support:** Classroom teaching assistants — contact the instructor or assigned TA in class.

## December 9 and 16, 2026 (09:00–13:00 Taiwan time)
The two live sessions are for the same group. Bring a laptop, charger, and access to your official NTPU student email. Check in with your correct student ID privately. You will receive one personal NVIDIA Brev coupon on December 9; do not share it, your password or verification code. Coupons expire March 31, 2027. The open-source Fundamentals of Deep Learning does not currently offer a certificate. The supplementary NTPU labs are not NVIDIA certification curricula.

| Time | Dec 9 — Foundations | Dec 16 — Application and review |
|---|---|---|
| 09:00–09:30 | Attendance, student email, coupon redemption, GPU setup | Attendance, recap, restore saved work |
| 09:30–10:30 | Runtime check, dataset visualization/preprocessing | Complete unfinished core experiments and compare results |
| 10:30–11:30 | Train MNIST/ASL ANN; inspect loss and accuracy | Guided CNN/YOLO demonstration as time permits |
| 11:30–12:30 | CNN training/validation, learning curves | Selected application, evaluation, inference and optional edge benchmarking |
| 12:30–13:00 | Save evidence, download notebook, stop instance | Save submissions, reflect; course evaluation once after final class |

The timing is a suggested classroom plan; follow instructor/TA announcements.
## Workshop presentation
[Download the 50-slide NVIDIA-themed student PowerPoint](../materials/NTPU_NVIDIA_DLI_2026_Student_Workshop.pptx). Review the GPU setup screenshots and core training workflow before class; the remaining computer-vision and edge AI labs are extension activities.

## Required core work (not every advanced notebook)
1. Open [Brev](https://brev.nvidia.com/), sign in with official student email, redeem your coupon under Billing → Redeem Code. Check remaining credit before deployment.
2. Open the [main repository](https://github.com/Seillab/NTPU-NVIDIA-DLI-Workshop-2026). Download the training manual and [core notebook](../notebooks/NTPU_NVIDIA_DLI_Complete_Workshop.ipynb). Use GitHub's Raw/Download control, not Save Page As.
3. Use the approved DLI launchable linked from README. Select an available T4/L4 and check estimated costs. If unavailable, click Change and choose another provider. Open Jupyter; upload notebook inside course tutorials directory (for the official ASL helper). Select the correct Python kernel.
4. Follow the manual; run GPU/CUDA and data checks. Run cells in order, inspect images and preprocessing; complete MNIST ANN, ASL ANN and ASL CNN as instructed. Compare models on the same split. Use your actual metrics, plots, and observations.
5. Choose **one** supplementary application only if assigned or after core work. Start with COCO8 variants for smoke tests; these tiny samples are not valid research benchmarks. Use independent train/val/test datasets for meaningful results.
6. Save notebooks, curves, metrics, confusion matrices, code/configs, checkpoints if requested, and experimental report. Use the [report template](EXPERIMENT_REPORT_TEMPLATE.md). Submit through the instructor-designated private submission channel; deadline and grading applicability will be announced in class.
7. Download and verify your files before stopping the GPU; confirm compute and storage status. Do not delete files until backups are verified.
8. Complete the [anonymous overall course evaluation](https://docs.google.com/forms/d/e/1FAIpQLSdxzutiKvLfJCf0EKWU96tgP4esKoIZDQst6G-s6PKjpkMCQQ/viewform) once after the final class, voluntarily. Not part of attendance or grades.

## Learning pathway
| Level | Laboratory | Outcome |
|---|---|---|
| Core | [Fundamentals](../notebooks/NTPU_NVIDIA_DLI_Complete_Workshop.ipynb) | ANN/CNN, train/validation/test, reproducibility |
| Essential extension | [Image classification](../notebooks/NTPU_Image_Classification_CNN_ResNet_ViT_Interactive_Lab.ipynb) | CNN vs ResNet vs ViT with transfer learning |
| Essential extension | [Detection](../notebooks/NTPU_YOLO26_Object_Detection_Interactive_Lab.ipynb) | YOLO26 boxes, metrics, inference |
| Essential extension | [Instance segmentation](../notebooks/NTPU_YOLO26_Instance_Segmentation_Interactive_Lab.ipynb) | Polygon annotations and masks |
| Essential extension | [Pose estimation](../notebooks/NTPU_YOLO26_Pose_Estimation_Interactive_Lab.ipynb) | Keypoints, skeleton, OKS |
| Essential extension | [Annotation and conversion](../notebooks/NTPU_Dataset_Annotation_Conversion_Interactive_Lab.ipynb) | Custom labels and leakage checks |
| Applied | [Object tracking](../notebooks/NTPU_YOLO26_Multi_Object_Tracking_Interactive_Lab.ipynb) | ByteTrack/BoT-SORT, track IDs and counts |
| Applied | [Grad-CAM](../notebooks/NTPU_GradCAM_Model_Explainability_Interactive_Lab.ipynb) | Inspect ResNet predictions |
| Advanced | [ViT](../notebooks/NTPU_ViT_Transfer_Learning_Interactive_Lab.ipynb) | Linear probe/fine-tuning, patch sensitivity |
| Advanced | [Anomaly detection](../notebooks/NTPU_Industrial_Anomaly_Detection_Interactive_Lab.ipynb) | Normal-only patch feature baseline, AOI |
| Advanced | [Optimization and edge](../notebooks/NTPU_YOLO26_Model_Optimization_Interactive_Lab.ipynb) | ONNX, TensorRT FP32/FP16/INT8, latency and parity |
 
## Success criteria and integrity
Use [environment instructions](ENVIRONMENT_AND_VALIDATION.md); inspect each data label, eliminate leakage, choose hyperparameters with validation only, freeze settings before test. Never fabricate results. Keep student IDs, coupon codes, identifiable images, private data and credentials out of this public repository. Use properly licensed data; no clinical or safety-critical deployment claims. If blocked, record error message (redact secrets) and ask TA/instructor.
