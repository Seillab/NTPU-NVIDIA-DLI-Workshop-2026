# Reproducible environment and runtime checklist
Use the instructor-approved NVIDIA Brev environment first. It may already provide CUDA-compatible PyTorch. Do not indiscriminately replace torch, torchvision, NVIDIA drivers, or TensorRT. For local or Jetson setup follow official hardware-specific instructions.
## Inspect and record
```python
import sys, platform, torch, torchvision
print(sys.version, platform.platform(), torch.__version__, torchvision.__version__)
print(torch.cuda.is_available(), torch.version.cuda)
if torch.cuda.is_available(): print(torch.cuda.get_device_name(0))
```
```bash
nvidia-smi
python -m pip check
python -m pip freeze > requirements-resolved.txt
```
Run core notebook in DLI environment before installing extensions. For missing optional packages from Jupyter use `%pip install ipywidgets ultralytics scikit-learn pandas matplotlib pyyaml pillow gdown` and restart kernel. On existing DLI environment inspect imports first; use a separate compatible kernel if necessary. Use [PyTorch official installation selector](https://pytorch.org/get-started/locally/) for matching torch/torchvision and CUDA. On Jetson follow [Ultralytics Jetson guide](https://docs.ultralytics.com/guides/nvidia-jetson). Do not install x86 CUDA wheels on ARM.
## Smoke test (instructor/TA before assigning)
- Confirm GPU, disk, runtime and widget rendering.
- Core: load MNIST + ASL helper; one short model run, plots and checkpoint.
- YOLO tasks: COCO8, COCO8-seg, COCO8-pose; data audit, 1–3 epochs, validation, one image prediction; optional ONNX export.
- Classification: CIFAR-10 small subset; one epoch CNN or frozen ResNet, validation.
- Annotation: synthetic COCO JSON or permitted small data; conversion task then audit.
- Tracking: short authorized video; 10–30 frames, both trackers.
- Grad-CAM: trusted ResNet18 and non-sensitive image.
- ViT: tiny subset, one epoch linear probe (GPU).
- AOI: permitted good/defect folder; verify score, heatmap and held-out labels.
- Optimization: ONNX FP32 first; TensorRT only on intended GPU. INT8 calibration uses representative training data.
- Capture exact versions, run status and actual errors. If training fails, reduce resolution/batch or consult TA; do not claim success.
## Current QA status
Notebook cell syntax checked locally; synthetic task annotation/preprocessing tests completed for detection, segmentation, pose. Extension dataset-conversion helper tests where indicated. Live GPU execution, actual dataset downloads and edge tests require the target runtime and are not represented as completed.
