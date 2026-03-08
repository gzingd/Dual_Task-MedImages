# Dual_Task-MedImages

Overview：
This repository provides the official implementation of our dual-task medical image analysis framework driven by Distribution-Aware Metric Learning (DAML). The framework supports both lesion classification and anatomical structure segmentation within a unified architecture, where each task is independently trained on its corresponding dataset and task collaboration is realized through a shared distribution-constrained embedding space.

Key Features：
Unified yet modular architecture: a single framework that independently supports classification (WBC) and segmentation (BraTS 2020) without requiring dual-annotated datasets
GCSNet: a lightweight encoder based on Channel-Structure Reorganization and ECA-based semantic weighting, achieving strong feature representation at only 1.82M parameters and 68M FLOPs
DAML module: distribution-aware metric learning with adaptive instance-level triplet loss, pixel-level contrastive loss, and cross-scale distribution alignment
Multi-level interpretability: effective integration of Grad-CAM classification attention and segmentation saliency under a spatial consistency constraint

# Tested environment
Ubuntu 22.04
Python 3.8+
PyTorch 2.1.0
CUDA 12.1
NVIDIA RTX A5000 (24GB)

Datasets
WBC Leukocyte Classification Dataset
Download from: Kaggle — Leukocyte Classification （https://www.kaggle.com/datasets/paultimothymooney/blood-cells）
Place under data/WBC/.
BraTS 2020 Brain Tumor Segmentation Dataset
Download from: BraTS 2020 Official （https://www.med.upenn.edu/cbica/brats2020/）
Place under data/BraTS2020/.
Expected directory structure:
