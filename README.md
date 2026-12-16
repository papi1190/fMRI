# Attentive U-Net for Accelerated MRI Reconstruction

### Region-of-Interest Prioritization in Deep Learning-Based Image Reconstruction

Patrick Pischulti  
Georgia Institute of Technology | Graduate Deep Learning Course

## Overview

This collaborative research project investigates deep learning
approaches to accelerated MRI reconstruction, with an emphasis
on prioritizing diagnostically relevant regions of interest (ROIs)
in single-coil knee scans from the fastMRI dataset.

The project explores alternative loss functions, attention
mechanisms, and image segmentation techniques to investigate
their impact on localized image reconstruction quality.

## Individual Technical Contributions

- Training of U-Net models using L1 loss with binary,
  Gaussian, and unweighted ROI configurations
- Implementation and evaluation of a custom loss function
  combining Structural Similarity Index (SSIM) and L1 loss
- Prototyping and implementation of a W-Net architecture
  for unsupervised image segmentation
- Preliminary evaluation of segmentation-based ROI mask generation
- Analysis and comparison of experimental results

## Technologies

- Python
- PyTorch
- PyTorch Lightning
- U-Net and W-Net architectures
- fastMRI and FashionMNIST datasets

## Technical Report

[Read the full technical report (PDF)](./Attentive-Unet.pdf)

## Source Code

The source code is maintained separately in the original
group project repository and is not included in this repository.