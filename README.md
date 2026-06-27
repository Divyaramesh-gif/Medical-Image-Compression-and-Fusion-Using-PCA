# 🧠 Medical Image Compression and Fusion Using PCA

**Python • Streamlit • OpenCV • NumPy • PCA • Medical Image Processing • Computer Vision**

A Streamlit-based application for **medical image fusion and compression** using **Principal Component Analysis (PCA)**. The system combines CT and MRI images into a single informative image while reducing storage requirements through image compression. It includes image registration, automatic PCA-based fusion, manual weight adjustment, and downloadable compressed outputs.

---

# 📖 Overview

Medical imaging techniques such as **Computed Tomography (CT)** and **Magnetic Resonance Imaging (MRI)** provide complementary diagnostic information. CT images highlight bone structures, while MRI images reveal soft tissues. Analyzing both images separately can be time-consuming for clinicians.

This project performs **multimodal image fusion** using **Principal Component Analysis (PCA)** and **Singular Value Decomposition (SVD)** to combine CT and MRI images into a single fused image while preserving important anatomical details. The application also supports image compression to reduce storage size without significant quality loss.

---

# 🚨 Problem Statement

Medical imaging systems generate large volumes of image data, making storage, transmission, and analysis challenging. Doctors often need to examine multiple imaging modalities separately, increasing diagnostic complexity.

This project addresses these challenges by:

* Combining CT and MRI images into a single fused image.
* Compressing fused images for efficient storage.
* Preserving important diagnostic information.
* Providing an interactive interface for medical image analysis.

---

# 🎯 Objectives

* Design a medical image fusion and compression system.
* Apply Principal Component Analysis (PCA) for dimensionality reduction.
* Register CT and MRI images before fusion.
* Generate a high-quality fused medical image.
* Reduce image storage requirements through compression.
* Assist healthcare professionals with improved image visualization.

---

# ✨ Features

* 📤 Upload CT and MRI images
* 🔄 Automatic image registration using OpenCV ECC
* 🧠 PCA-based automatic fusion
* 🎚️ Manual adjustment of CT and MRI contribution weights
* 🗜️ JPEG compression with adjustable quality
* 📊 Real-time file size comparison
* 🖼️ Display original aligned and fused images
* 💾 Download compressed fused image
* 🌐 Interactive Streamlit web interface

---

# ⚙️ Methodology

1. Upload CT and MRI images.
2. Resize and normalize the images.
3. Perform image registration for anatomical alignment.
4. Extract principal components using PCA.
5. Compute fusion weights using Singular Value Decomposition (SVD).
6. Generate the fused medical image.
7. Compress the fused image using JPEG.
8. Display and download the final compressed image.

---

# 🏗️ System Architecture

```text
CT Image          MRI Image
     │                │
     └──────► Image Preprocessing ◄──────┘
                    │
            Image Registration
                    │
          PCA + SVD Weight Calculation
                    │
             Medical Image Fusion
                    │
            JPEG Compression
                    │
      Display & Download Results
```

---

# 🛠️ Tech Stack

| Component            | Technology                         |
| -------------------- | ---------------------------------- |
| Programming Language | Python                             |
| User Interface       | Streamlit                          |
| Image Processing     | OpenCV                             |
| Numerical Computing  | NumPy                              |
| Fusion Algorithm     | Principal Component Analysis (PCA) |
| Matrix Decomposition | Singular Value Decomposition (SVD) |

---


# 🚀 Installation

Clone the repository

```bash
git clone https://github.com/Divyaramesh-gif/Medical-Image-Compression-and-Fusion-Using-PCA.git
```

Go to the project directory

```bash
cd Medical-Image-Compression-and-Fusion-Using-PCA
```

Install dependencies

```bash
pip install -r requirements.txt
```

Run the application

```bash
streamlit run src/app.py
```

---

# 💻 Usage

1. Launch the Streamlit application.
2. Upload a CT image.
3. Upload an MRI image.
4. Choose either:

   * Auto (PCA)
   * Manual Weight Selection
5. Adjust JPEG compression quality if required.
6. View the fused medical image.
7. Download the compressed fused image.

---

# 📈 Applications

* Medical Image Fusion
* Medical Image Compression
* Clinical Decision Support
* Radiology Image Analysis
* Medical Imaging Research
* Computer Vision in Healthcare
* Medical Education

---

# 🔮 Future Enhancements

* Deep Learning-based Image Fusion (CNN)
* Automatic Weight Optimization
* Support for 3D Medical Images
* DICOM File Support
* Performance Evaluation using PSNR, SSIM, and MSE
* Real-Time Clinical Deployment
* Cloud-Based Medical Image Processing

---

# 👥 Team

**Divya R**
**Harshmitha**
**Samhita M**
**Mukesh**

**Team 10 • AIE-A**

**Amrita Vishwa Vidyapeetham**

---

# ⚠️ Disclaimer

This project is developed for **educational and research purposes only**. It is not intended to replace professional medical diagnosis or clinical decision-making.

---

# 📄 License

This project is licensed under the **MIT License**.
