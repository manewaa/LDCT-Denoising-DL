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

## Methodology & Architecture

The proposed Hybrid U-Net architecture combines the local spatial awareness of CNNs with the global context comprehension of Vision Transformers.

<p align="center">
  <img src="images/hybridunetarchitecture1.jpg" width="80%" alt="Hybrid U-Net Architecture">
</p>

---

## Training Dynamics

The models were trained using a multi-parametric loss function. The training curves below demonstrate the convergence and stability of the evaluated architectures across 15 epochs.

<p align="center">
  <img src="images/loss engl.jpg" width="32%" title="Training Loss">
  <img src="images/psnrengl.jpg" width="32%" title="PSNR Curve">
  <img src="images/ssimeng.jpg" width="32%" title="SSIM Curve">
</p>

---

## Quantitative Evaluation & Trade-offs

A critical aspect of this study is the **Perception-Distortion Trade-off**. Standard metrics (PSNR/SSIM) often favor over-smoothed images. The scatter plots below illustrate how the perceptually-optimized Hybrid models achieve an optimal balance between mathematical noise reduction and realistic texture preservation (LPIPS).

<p align="center">
  <img src="images/psnrssim.png" width="49%" title="PSNR vs SSIM">
  <img src="images/psnrlpips.png" width="49%" title="PSNR vs LPIPS">
</p>

### Frequency Domain Analysis (NPS)
To objectively validate texture preservation in non-homogeneous anatomical regions, a Noise Power Spectrum (NPS) analysis was conducted. 

<p align="center">
  <img src="images/npscurve.png" width="60%" alt="NPS Curve">
</p>

---

## Qualitative & Clinical Results

Visual comparisons of the reconstructed outputs. The perceptually optimized models effectively suppress quantum noise while strictly preserving fine anatomical microstructures, avoiding the "plastic" artifacts typical of baseline CNNs.

<p align="center">
  <img src="images/hybridunetteliko.png" width="90%" alt="Qualitative Results Grid">
</p>

---

###  Notice on Code Availability
*This research is currently under review for publication and presentation at the **MP RAD Conference**.* 

*To comply with academic and conference publishing guidelines regarding prior publication, the full source code (`.py` files) and pre-trained weights will remain private. They will be made fully open-source and publicly available in this repository immediately following the official acceptance and publication of the thesis and conference abstract.*

---

##  Author & Connect

**Konstantinos Manesiotis**  
*Biomedical Engineer | Medical AI Researcher | Deep Learning for Medical Imaging | Specialized in LDCT Denoising*

If you have any questions regarding this research, the methodologies implemented, or potential collaborations, feel free to reach out:

* 🔗 **LinkedIn:** [Connect with me on LinkedIn](https://www.linkedin.com/in/konstantinos-manesiotis)
* 📧 **Email:** [k.manesiotis@outlook.com](mailto:k.manesiotis@outlook.com)
