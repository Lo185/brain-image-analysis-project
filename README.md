# Medical Image Processing and Brain Tumor Segmentation

## Project Overview

This project explores classical image processing and deep learning techniques for medical image analysis, with a particular focus on brain tissue segmentation and automatic glioma segmentation from Magnetic Resonance Imaging (MRI).

The project combines mathematical foundations of digital image processing, intensity-based segmentation, morphological operations, and U-Net-based semantic segmentation using the BraTS dataset.

## Project Objectives

- Investigate mathematical foundations of digital image processing.
- Apply image enhancement and noise reduction techniques.
- Perform automatic brain tissue segmentation using threshold-based methods.
- Investigate the impact of image interpolation on segmentation accuracy.
- Develop a deep learning pipeline for automatic brain tumor segmentation.
- Evaluate model performance and generalization on unseen MRI data.
- Explore multimodal MRI segmentation as an extension to single-modality approaches.

## Methodology

### 1. Digital Image Processing Fundamentals

- Fourier transformation and spatial frequency analysis.
- Nyquist–Shannon sampling theorem.
- Image reconstruction.
- Image quantization and color representation.
- Gamma correction and intensity transformations.
- Contrast enhancement and grey-level compression.

### 2. Classical Brain Tissue Segmentation

The classical image processing component focuses on segmenting brain images into three distinct regions:

| Class | Region | Visualization |
|---|---|---|
| 0 | Background | Red |
| 1 | Grey matter | Green |
| 2 | White matter | Blue |

The methodology includes:

- Median filtering for salt-and-pepper noise removal.
- Two-stage Otsu thresholding.
- Intensity histogram analysis.
- Binary segmentation mask generation.
- RGB segmentation visualization.
- Morphological operations and boundary extraction.
- Bilinear and nearest-neighbor interpolation.
- Comparative analysis of segmentation before and after image upsampling.

### 3. Deep Learning-Based Glioma Segmentation

A U-Net-based semantic segmentation pipeline using PyTorch and MONAI, designed to identify four regions from brain MRI scans:

- Background / non-tumor tissue.
- Edema.
- Growing tumor region.
- Necrotic core.

#### Data Preprocessing

- MRI image and segmentation label loading.
- Data augmentation.
- Consistent spatial transformations of images and segmentation masks.
- Patient-level training, validation, and testing splits.
- Automated data loading.

#### Model Training

- U-Net architecture.
- Supervised multiclass semantic segmentation.
- Epoch-wise validation.
- Early stopping.
- Model checkpointing.
- Validation-based model selection.

#### Performance Evaluation

- Segmentation performance assessment on unseen test data.
- Quantitative evaluation using suitable segmentation metrics.
- Comparison between predicted and ground-truth segmentation masks.

### 4. Multimodal MRI Segmentation — Optional Extension

Investigation of the potential benefits of combining multiple MRI modalities:

- T1-weighted MRI (T1).
- T2-weighted MRI (T2).
- Contrast-enhanced T1-weighted MRI (T1ce).

The objective is to compare single-modality and multimodal segmentation approaches and investigate their impact on model performance, robustness, and generalization.

## Dataset

The deep learning component uses the Brain Tumor Segmentation (BraTS) dataset, a benchmark dataset for medical image segmentation research.


BraTS dataset information — registration required via Synapse or Dataset information: [BraTS Challenge](https://www.med.upenn.edu/cbica/brats/)

## Technologies and Frameworks

- Python
- PyTorch
- MONAI
- U-Net
- Digital Image Processing
- Computer Vision
- Deep Learning

## Research Areas

- Artificial Intelligence in Healthcare
- Medical Image Analysis
- Biomedical Image Processing
- Semantic Segmentation
- Deep Learning for Computer Vision
- Multimodal Learning
- Scientific Computing

## Academic Context

This project was developed as part of the Master in Data Science programme at the University of Luxembourg.

It bridges theoretical image processing concepts with practical deep learning applications in medical imaging.

## Disclaimer

This project is intended for academic and research purposes only and is not designed for clinical diagnosis or medical decision-making.








