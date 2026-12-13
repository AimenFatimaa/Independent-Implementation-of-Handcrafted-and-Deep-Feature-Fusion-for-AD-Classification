# Independent Implementation of Handcrafted and Deep Feature Fusion for AD Classification

## Overview

This repository presents an independent, adapted implementation inspired by the research paper:

**“3D Shearlet-Based Descriptors Combined with Deep Features for the Classification of Alzheimer's Disease Based on MRI Data”** by Sadiq Alinsaif and Jochen Lang (2021).

This implementation explores a related feature-fusion strategy using ADNI-derived structural MRI data. It combines handcrafted texture descriptors extracted directly from MRI slices with deep features obtained from a fine-tuned MobileNetV2 network.

The implementation was developed independently for research and comparative analysis purposes. It is an adaptation of the paper's general feature-fusion approach, **not an exact reproduction of the original methodology**.

## Research Objective

To investigate whether combining handcrafted MRI texture descriptors with deep CNN features can improve the classification of Alzheimer's disease (AD) and cognitively normal (CN) subjects.

## Dataset

The implementation uses preprocessed structural MRI volumes from the ADNI dataset, organized into two diagnostic categories:

- **AD (Alzheimer's Disease):** Label 1
- **CN (Cognitively Normal):** Label 0

The dataset contains 848 MRI scans associated with 843 subject roots.

### Subject-wise Data Split

The data were divided into training, validation, and test sets using a 70:15:15 subject-wise splitting strategy.

| Split | MRI scans |
|---|---:|
| Training | 595 |
| Validation | 126 |
| Testing | 127 |
| **Total** | **848** |

Subject roots were used to group scans before assigning them to the respective splits.

## Methodology

The implemented pipeline consists of handcrafted feature extraction, deep feature learning, feature fusion, and classification.

### 1. Handcrafted Feature Extraction

Three types of handcrafted descriptors are extracted from selected slices of each 3D MRI volume.

- **Local Binary Pattern (LBP):** Extracts local texture patterns using uniform LBP histograms.
- **LOSIB-like descriptors:** Combines LBP histograms computed at multiple radii (1 and 2).
- **SFTA-style descriptors:** Uses multi-level Otsu thresholding to derive intensity, area, and fractal-dimension-related descriptors.

For each MRI volume, up to 20 slices are sampled. The descriptors are calculated for individual slices and averaged to produce a feature vector.

The resulting handcrafted representation contains **45 features per MRI scan**:

| Feature type | Number of features |
|---|---:|
| LBP | 10 |
| LOSIB-like | 20 |
| SFTA-style | 15 |
| **Total** | **45** |

These are implementation-specific descriptors. In particular, the LOSIB and SFTA components are approximations of the named descriptor approaches rather than claims of exact reproduction of their original formulations.

### 2. Deep Feature Extraction Using MobileNetV2

MobileNetV2 pretrained on ImageNet is adapted to process stacked MRI slices.

- 90 slices are sampled from each MRI volume.
- Each slice is resized to 150 × 150 pixels.
- The slices are stacked to form a 90-channel input.
- The first convolutional layer is modified to accept 90 input channels.
- The network is fine-tuned using the AD-versus-CN training data.

The feature extractor produces a **1,280-dimensional deep feature vector** for each MRI scan.

### 3. Feature Fusion

The handcrafted and deep feature representations are concatenated:

- Deep features: 1,280 dimensions
- Handcrafted features: 45 dimensions
- **Fused representation: 1,325 dimensions**

The fused feature vectors are used for two classification approaches.

### 4. Classification Approaches

**Approach 1: Support Vector Machine (SVM)**

An RBF-kernel SVM is trained on the concatenated handcrafted and deep features.

- Kernel: RBF
- C: 3
- Probability estimation: Enabled

**Approach 2: Custom 1D CNN**

A custom 1D convolutional neural network processes the fused 1,325-dimensional feature vectors.

The network consists of four convolutional blocks followed by adaptive max pooling and fully connected layers. It produces two-class predictions for AD and CN.

## Experimental Results

The following results were obtained on the held-out test set of 127 MRI scans.

### SVM Results

| Metric | Score |
|---|---:|
| Accuracy | 77.17% |
| Macro Precision | 77% |
| Macro Recall | 77% |
| Macro F1-score | 77% |

Class-wise performance:

| Class | Precision | Recall | F1-score |
|---|---:|---:|---:|
| CN (0) | 0.78 | 0.79 | 0.79 |
| AD (1) | 0.76 | 0.75 | 0.75 |

### Custom 1D CNN Results

| Metric | Score |
|---|---:|
| Accuracy | 67.72% |
| Macro Precision | 68% |
| Macro Recall | 67% |
| Macro F1-score | 67% |

Class-wise performance:

| Class | Precision | Recall | F1-score |
|---|---:|---:|---:|
| CN (0) | 0.68 | 0.75 | 0.71 |
| AD (1) | 0.67 | 0.59 | 0.63 |

The SVM achieved higher test accuracy than the custom 1D CNN in this experiment. These are preliminary results from the current implementation and should not be interpreted as results reported by the original paper.

## Limitations
- The LOSIB and SFTA components are implementation-specific approximations.
- The MobileNetV2 first convolutional layer is replaced to accommodate 90 input channels and is initialized separately from the pretrained weights.
- The fine-tuning process runs for a fixed number of epochs; the implementation does not demonstrate best-checkpoint selection or early stopping.
- The custom 1D CNN shows a substantial difference between training and validation performance, suggesting overfitting.
- The reported results are based on one held-out split and require further validation.

The original MRI volumes and generated participant-level feature CSV files are not included in this repository. However, sample feature sets are added. Access to the corresponding ADNI-derived data is required to run the complete pipeline.

Dataset paths in the notebook should be updated to match the local environment.

## Reference

Alinsaif, S., Lang, J., & Alzheimer's Disease Neuroimaging Initiative. (2021). 3D shearlet-based descriptors combined with deep features for the classification of Alzheimer's disease based on MRI data. *Computers in Biology and Medicine, 138*, 104879.

https://doi.org/10.1016/j.compbiomed.2021.104879
