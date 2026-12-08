# NTPU × NVIDIA DLI — Fundamentals of Deep Learning

**National Taipei University · Department of Electrical Engineering**  
Instructor: Dr. Haobijam Basanta  
Live, in-person workshop · 51 students

| Session | Date | Taiwan time (UTC+8) |
|---|---|---|
| Day 1 | Wednesday, December 9, 2026 | 09:00–13:00 |
| Day 2 | Wednesday, December 16, 2026 | 09:00–13:00 |

## Start here — student instructions and course roadmap

**[Read the complete student start guide first](docs/STUDENT_START_HERE.md).** It covers Dec 9 and Dec 16, Brev check-in, notebook download, learning pathway, expected evidence, and submission. Finish the core Fundamentals notebook first. The additional extension labs are for assigned or self-paced practice; students are not expected to complete all 11 notebooks during the two workshops.

| Course resource | Purpose |
|---|---|
| [Student Start Here](docs/STUDENT_START_HERE.md) | Session schedule, required workflow, optional labs |
| [Environment and Validation Checklist](docs/ENVIRONMENT_AND_VALIDATION.md) | GPU, reproducibility, package compatibility, smoke test |
| [Experiment Report Template](docs/EXPERIMENT_REPORT_TEMPLATE.md) | Standardized results and reflection |
| [Assessment and Course Outcomes](docs/ASSESSMENT_AND_OUTCOMES.md) | Proposed rubric and competency mapping |
| [Teaching Portfolio Guide](docs/TEACHING_PORTFOLIO_GUIDE.md) | Privacy-preserving evidence and improvement cycle |

### Further interactive practical notebooks

| Additional notebook | Level | Files |
|---|---|---|
| Image classification (CNN, ResNet, ViT) | Core extension | [View](notebooks/NTPU_Image_Classification_CNN_ResNet_ViT_Interactive_Lab.ipynb) · [Download](https://raw.githubusercontent.com/Seillab/NTPU-NVIDIA-DLI-Workshop-2026/main/notebooks/NTPU_Image_Classification_CNN_ResNet_ViT_Interactive_Lab.ipynb) |
| Multi-object tracking (ByteTrack, BoT-SORT) | Applied | [View](notebooks/NTPU_YOLO26_Multi_Object_Tracking_Interactive_Lab.ipynb) · [Download](https://raw.githubusercontent.com/Seillab/NTPU-NVIDIA-DLI-Workshop-2026/main/notebooks/NTPU_YOLO26_Multi_Object_Tracking_Interactive_Lab.ipynb) |
| Dataset annotation and conversion | Core extension | [View](notebooks/NTPU_Dataset_Annotation_Conversion_Interactive_Lab.ipynb) · [Download](https://raw.githubusercontent.com/Seillab/NTPU-NVIDIA-DLI-Workshop-2026/main/notebooks/NTPU_Dataset_Annotation_Conversion_Interactive_Lab.ipynb) |
| Explainability (Grad-CAM) | Applied | [View](notebooks/NTPU_GradCAM_Model_Explainability_Interactive_Lab.ipynb) · [Download](https://raw.githubusercontent.com/Seillab/NTPU-NVIDIA-DLI-Workshop-2026/main/notebooks/NTPU_GradCAM_Model_Explainability_Interactive_Lab.ipynb) |
| Model optimization (FP32/FP16/INT8) | Advanced | [View](notebooks/NTPU_YOLO26_Model_Optimization_Interactive_Lab.ipynb) · [Download](https://raw.githubusercontent.com/Seillab/NTPU-NVIDIA-DLI-Workshop-2026/main/notebooks/NTPU_YOLO26_Model_Optimization_Interactive_Lab.ipynb) |
| Industrial anomaly detection | Advanced | [View](notebooks/NTPU_Industrial_Anomaly_Detection_Interactive_Lab.ipynb) · [Download](https://raw.githubusercontent.com/Seillab/NTPU-NVIDIA-DLI-Workshop-2026/main/notebooks/NTPU_Industrial_Anomaly_Detection_Interactive_Lab.ipynb) |
| Vision Transformer transfer learning | Advanced | [View](notebooks/NTPU_ViT_Transfer_Learning_Interactive_Lab.ipynb) · [Download](https://raw.githubusercontent.com/Seillab/NTPU-NVIDIA-DLI-Workshop-2026/main/notebooks/NTPU_ViT_Transfer_Learning_Interactive_Lab.ipynb) |


**Quality status:** All notebook Python cells compile. Synthetic annotation conversion checks passed; the three YOLO core extensions also passed synthetic annotation, geometry, preprocessing and leakage tests. Actual GPU training, downloads, and physical-device execution remain to be confirmed by the instructor/TA on the intended runtime. Report measured outcomes only.

## Student materials

| Resource | Download |
|---|---|
| Detailed 48-slide student workshop presentation (Dec 9 and 16) | [PowerPoint (.pptx)](materials/NTPU_NVIDIA_DLI_2026_Student_Workshop.pptx) · [Download](https://github.com/Seillab/NTPU-NVIDIA-DLI-Workshop-2026/raw/refs/heads/main/materials/NTPU_NVIDIA_DLI_2026_Student_Workshop.pptx) |
| Detailed student training manual | [Word document](materials/NTPU_NVIDIA_DLI_Student_Training_Manual.docx) |
| Complete practical training notebook | [View notebook](notebooks/NTPU_NVIDIA_DLI_Complete_Workshop.ipynb) · [Download raw notebook](https://raw.githubusercontent.com/Seillab/NTPU-NVIDIA-DLI-Workshop-2026/main/notebooks/NTPU_NVIDIA_DLI_Complete_Workshop.ipynb) |
| YOLO26 object detection interactive lab | [View notebook](notebooks/NTPU_YOLO26_Object_Detection_Interactive_Lab.ipynb) · [Download raw notebook](https://raw.githubusercontent.com/Seillab/NTPU-NVIDIA-DLI-Workshop-2026/main/notebooks/NTPU_YOLO26_Object_Detection_Interactive_Lab.ipynb) |
| YOLO26 instance segmentation interactive lab | [View notebook](notebooks/NTPU_YOLO26_Instance_Segmentation_Interactive_Lab.ipynb) · [Download raw notebook](https://raw.githubusercontent.com/Seillab/NTPU-NVIDIA-DLI-Workshop-2026/main/notebooks/NTPU_YOLO26_Instance_Segmentation_Interactive_Lab.ipynb) |
| YOLO26 pose estimation interactive lab | [View notebook](notebooks/NTPU_YOLO26_Pose_Estimation_Interactive_Lab.ipynb) · [Download raw notebook](https://raw.githubusercontent.com/Seillab/NTPU-NVIDIA-DLI-Workshop-2026/main/notebooks/NTPU_YOLO26_Pose_Estimation_Interactive_Lab.ipynb) |
| Blank attendance register (both sessions) | [Printable PDF](attendance/NTPU_NVIDIA_DLI_Student_Attendance_Register.pdf) · [Editable Word](attendance/NTPU_NVIDIA_DLI_Student_Attendance_Register.docx) |

> **Required:** Use your official NTPU student email address and correct student ID. Provide identifying details only to the instructor through the designated attendance process; do not post them on GitHub. Bring your laptop and charger. Each student receives one private, single-use Brev coupon in class on December 9. The coupons expire March 31, 2027. Do not share your coupon, passwords or verification codes.

## Step 1 — Check in and redeem your Brev credit

1. Sign in to [NVIDIA Brev](https://brev.nvidia.com/) using your official NTPU student email.
2. Verify your student ID and email with the instructor at attendance check-in.
3. Receive your personal coupon from the instructor.
4. In the Brev console, select **Billing → Redeem Code → Enter Code → Redeem**.
5. Confirm your credit balance. If a pasted value fails, remove extra spaces or type it manually. Never expose the code in screenshots or submissions.

## Step 2 — Launch the approved GPU environment

1. Open the [official NVIDIA DLI course repository](https://github.com/NVDLI/fundamentals-of-deep-learning) and follow its Brev launch link, or use the [approved course launchable](https://brev.nvidia.com/launchable/deploy?launchableID=env-3HUPbrETfS4CL0KfnkvdQh5VU9y&nvid=nv-bnr-294524).
2. Select the recommended T4 or L4 GPU and check the estimated hourly cost. If compute is unavailable, use **Change** and select another T4/L4 provider.
3. Deploy, wait for the environment to become available, and open its Jupyter notebook.
4. Download the workshop notebook above and upload it into the DLI tutorials folder so the official ASL dataset helper is available.
5. Select the provided Python kernel. Start with the runtime verification cells; confirm CUDA is available and the GPU is detected.

```python
import torch
print(torch.cuda.is_available())
if torch.cuda.is_available():
    print(torch.cuda.get_device_name(0))
```

## Step 3 — Conduct the training experiments

Run notebook cells in order. Inspect image samples, class distributions and tensors; preprocess the data; train and validate models; save the outputs.

- Lab 1: MNIST digit recognition (ANN)
- Lab 2: American Sign Language (ASL) classification (ANN)
- Lab 3: ASL classification (CNN)
- Compare accuracy, macro precision, recall, F1, losses, confusion matrices and misclassified images. Compare ASL ANN vs CNN using the same split.
- Save and reload model checkpoints; perform inference.
- Record actual results, not assumed or copied figures. MNIST downloads through torchvision; ASL uses the official course data helper or instructor-provided CSVs.

## Step 4 — Save and submit

- Save the completed notebook with executed outputs, exported results ZIP, model comparison table, training and validation curves, confusion matrices, prediction examples, and written findings.
- Follow the instructor's private submission channel and naming instructions. Do not upload completed submissions or attendance records to this public repository.
- Download and verify your files before stopping the GPU instance. Follow the instructor's instructions about storage and compute charges.

## Extension lab — YOLO26 object detection and edge deployment

This independent NTPU laboratory extends Deep Learning for Image Analysis. Open the [interactive YOLO26 notebook](notebooks/NTPU_YOLO26_Object_Detection_Interactive_Lab.ipynb) in Brev JupyterLab or a compatible local GPU environment.

1. Verify the GPU/CUDA and use the GUI to select COCO8 (smoke test), a trusted ZIP URL, a local directory/mounted Drive, or a public Google Drive ZIP.
2. Audit split integrity, annotations, class IDs, normalized bounding boxes, and exact cross-split duplicate images.
3. Explore labeled data, class imbalance, object geometry, spatial heatmaps, and letterbox/flip preprocessing.
4. Select model size and hyperparameters with widgets, train and monitor early stopping, and save best/last checkpoints.
5. Compare training runs, validation and independent test metrics (if available), per-class heatmaps, PR/F1 curves, confusion matrices, and error examples.
6. Predict with images, directories, video, and a kernel-accessible local/USB webcam or authorized RTSP stream. Cloud Brev kernels cannot ordinarily access a laptop camera directly.
7. Export ONNX/OpenVINO/TorchScript or target-specific TensorRT, and benchmark latency, FPS and validation parity. Build TensorRT on the intended NVIDIA edge GPU.
8. Package selected evidence and submit privately. No real GPU run results are supplied; run the lab and record your actual findings.

**Note:** COCO8 is a smoke-test dataset, not a meaningful evaluation benchmark. Use an authorized independent test split and validate on the intended edge device. The notebook's Python cells were syntax-checked and synthetic annotation integrity tests passed; live GPU training and deployment must be verified on Brev/target hardware.

## Extension labs — YOLO26 segmentation and pose estimation

These independent notebooks share the detection lab's GUI-based workflow while using task-specific annotations, training models, metrics and deployment outputs.

| Laboratory | Model | Demonstration dataset | Key results |
|---|---|---|---|
| [Object detection](notebooks/NTPU_YOLO26_Object_Detection_Interactive_Lab.ipynb) | YOLO26n / s / m / l / x | COCO8 | Bounding boxes, box AP, precision and recall |
| [Instance segmentation](notebooks/NTPU_YOLO26_Instance_Segmentation_Interactive_Lab.ipynb) | YOLO26n-seg / s-seg / m-seg / l-seg / x-seg | COCO8-seg | Polygon mask overlays, mask coverage heatmap, box and mask AP |
| [Pose estimation](notebooks/NTPU_YOLO26_Pose_Estimation_Interactive_Lab.ipynb) | YOLO26n-pose / s-pose / m-pose / l-pose / x-pose | COCO8-pose | Keypoint skeleton/visibility heatmaps, box and OKS-based pose AP |

Both additional notebooks include URL / Drive / directory data loading, task-specific annotation audits, interactive hyperparameters, early stopping, best/last weights, learning curves, per-class metrics, box confusion matrices, image/video/local webcam inference, ONNX/OpenVINO/TensorRT/TorchScript export and parity checks. COCO8 variants are smoke-test data, not meaningful research benchmarks. Students must run the notebooks on Brev or their own compatible environment and measure actual results. Synthetic annotation, geometry, preprocessing and leakage checks passed; GPU training and edge runtime testing remain to be performed.

## End-of-course evaluation (Deep Learning for Image Analysis)

**For enrolled NTPU students only — complete once after the final class.**

[Open the anonymous course evaluation](https://docs.google.com/forms/d/e/1FAIpQLSdxzutiKvLfJCf0EKWU96tgP4esKoIZDQst6G-s6PKjpkMCQQ/viewform)

Reflect on the entire Fall 2026 course, including lectures, assignments, hands-on image analysis and the NVIDIA DLI workshop. The survey contains 16 rating statements and two optional reflections, and takes approximately 3–4 minutes.

- Share honest, constructive feedback about teaching, TA support, EMI, workload, practical learning, technical skills and course recommendations.
- Participation is voluntary and does not affect grades or attendance. No name, student ID or email is collected; do not include identifying details in comments.
- Individual responses remain private. Only aggregated ratings and de-identified summaries may be used for course improvement, prospective student guidance and teaching portfolios.

## Additional learning and support

- [NVIDIA DLI open-source Fundamentals of Deep Learning](https://github.com/NVDLI/fundamentals-of-deep-learning)
- [NVIDIA Brev Getting Started](https://docs.nvidia.com/brev/latest/getting-started/overview)
- [PyTorch Learn the Basics](https://docs.pytorch.org/tutorials/beginner/basics/intro.html)
- Brev technical support: brev-support@nvidia.com

**Certificate notice:** The open-source Fundamentals of Deep Learning course does not currently offer a certificate of completion according to the educator's approval email.

These NTPU classroom materials supplement the official NVIDIA course; they are not an official NVIDIA certification program.
