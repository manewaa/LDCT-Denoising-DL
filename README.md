# LDCT-Denoising-DL: A Comparative Study of Deep Learning Architectures

## Overview
Low-Dose Computed Tomography (LDCT) is a clinical necessity for minimizing ionizing radiation exposure. However, the resulting images suffer from severe quantum noise and artifacts, which can obscure critical anatomical details. 

This repository serves as the portfolio and comparative analysis for my thesis research, focusing on the design, implementation, and evaluation of advanced Deep Learning architectures for effective medical image denoising. The study explores the fundamental Perception-Distortion Trade-off, demonstrating that preserving physiological anatomical texture is often clinically more valuable than absolute mathematical noise removal.

## Models Investigated
To systematically address the limitations of standard automated metrics (oversmoothing), an evolutionary approach was taken across the following architectures:

1. **U-Net** (Baseline)
2. **Attention U-Net**
3. **Coordinate Attention U-Net**
4. **Swin U-Net** (Pure Vision Transformer approach)
5. **Hybrid U-Net** (Combining CNN local spatial awareness with Transformer global context)
6. **Hybrid U-Net GAN** (Adversarial training for realistic texture preservation)

## Dataset & Training
* **Data:** Mayo Clinic Low-Dose CT dataset, sourced from Kaggle (pre-processed to 256×256 resolution).
* **Optimization:** Multi-parametric loss function framework combining spatial, perceptual, and frequency-domain losses.
* **Upsampling Techniques Evaluated:** Comparative analysis of upsampling methods including standard Bilinear interpolation, PixelShuffle (Sub-Pixel CNN), and the dynamic upsampling system DySample to minimize upsampling artifacts.

## Evaluation & Clinical Validation
Beyond standard mathematical metrics (PSNR, SSIM, LPIPS), the final evaluation of these models was conducted through an independent blind clinical study with specialized radiologists. The clinical feedback empirically confirmed that the perceptually optimized Hybrid architectures significantly outperform baselines in preserving fine anatomical microstructures and maintaining diagnostic confidence.

---

### ⚠️ Notice on Code Availability
*This research is currently under review for publication and presentation at the **MP RAD Conference**.* 

*To comply with academic and conference publishing guidelines regarding prior publication, the full source code (`.py` files) and pre-trained weights will remain private. They will be made fully open-source and publicly available in this repository immediately following the official acceptance and publication of the thesis and conference abstract.*
