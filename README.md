# Medical Image Fusion using PCA and SVD

A medical image fusion system that combines CT and MRI images into a single high-quality image using Principal Component Analysis (PCA) and Singular Value Decomposition (SVD). The project enhances diagnostic visualization by preserving complementary information from both imaging modalities while reducing computational complexity.

---

## Overview

Medical imaging often requires information from multiple modalities for accurate diagnosis. CT images provide detailed structural information, whereas MRI images capture soft tissue characteristics. Viewing these images separately can make analysis more challenging.

This project implements a hybrid PCA-SVD image fusion technique that integrates the strengths of both modalities into a single fused image. The proposed approach extracts significant image features using Singular Value Decomposition (SVD) and computes optimal fusion weights using Principal Component Analysis (PCA), producing an image with improved visual quality and reduced redundancy.

---

## Features

- Hybrid PCA-SVD based image fusion
- CT and MRI image fusion
- Image normalization before processing
- Feature extraction using Singular Value Decomposition
- Fusion weight computation using Principal Component Analysis
- Automatic fused image generation
- Fusion quality evaluation using PSNR and MSE
- Simple and interactive Streamlit interface

---

## System Workflow

```text
Input CT Image + MRI Image
            │
            ▼
     Image Preprocessing
            │
            ▼
      Image Normalization
            │
            ▼
      SVD Feature Extraction
            │
            ▼
     PCA Weight Calculation
            │
            ▼
        Image Fusion
            │
            ▼
      Fused Medical Image
            │
            ▼
 Performance Evaluation
 (PSNR and MSE)
```

---

## Technology Stack

| Category | Technology |
|----------|------------|
| Programming Language | Python |
| User Interface | Streamlit |
| Image Processing | OpenCV |
| Numerical Computing | NumPy |
| Algorithm | Principal Component Analysis (PCA) |
| Matrix Decomposition | Singular Value Decomposition (SVD) |

---

## Project Structure

```text
Medical-Image-Fusion/
│
├── fusion.py
├── fusion2.py
├── code.py
├── README.md
├── LICENSE
└── requirements.txt
```

---

## Installation

Clone the repository

```bash
git clone https://github.com/yourusername/Medical-Image-Fusion.git
```

Navigate to the project folder

```bash
cd Medical-Image-Fusion
```

Install the required dependencies

```bash
pip install -r requirements.txt
```

Run the application

```bash
streamlit run fusion.py
```

---

## Methodology

The proposed fusion framework follows these steps:

1. Load CT and MRI images.
2. Normalize image intensities.
3. Apply Singular Value Decomposition (SVD) to extract significant image features.
4. Compute optimal fusion weights using Principal Component Analysis (PCA).
5. Generate the fused image by combining weighted features.
6. Evaluate the quality of the fused image using PSNR and MSE.

---

## Applications

- Medical image analysis
- Clinical diagnosis support
- Radiology research
- Medical image preprocessing
- Healthcare AI research
- Computer-aided diagnosis

---

## Future Enhancements

- Support for PET, Ultrasound, and X-ray image fusion
- Deep learning-based fusion techniques
- Real-time image fusion
- Multi-modal medical image support
- GPU-accelerated processing
- Additional image quality evaluation metrics

---

## Contributors

**Group 10**

- Divya R
- Harishmitha
- M Samhita
- Mukesh

Amrita Vishwa Vidyapeetham  
School of Artificial Intelligence

---

## License

This project is licensed under the MIT License. See the LICENSE file for more information.
This project is licensed under the **MIT License**.
