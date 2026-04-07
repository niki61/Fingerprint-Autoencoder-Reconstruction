# Fingerprint Reconstruction using Convolutional Autoencoders

## 📌 Project Overview
This project implements a **Convolutional Autoencoder (CAE)** to perform image reconstruction and latent space embedding for fingerprint biometrics. The model is designed to compress fingerprint images into a low-dimensional latent vector and then reconstruct the original image, which is a foundational step for biometric de-noising, enhancement, and automated identification systems.

## ✨ Key Features
- **Image Preprocessing Pipeline:** Includes grayscale conversion, resizing to 128x128, Histogram Equalization for contrast enhancement, and Gaussian Blurring for noise reduction.
- **Deep Architecture:** Features a symmetric Encoder-Decoder architecture using Convolutional and UpSampling layers.
- **Latent Space Extraction:** A dense 128-unit bottleneck layer that captures the core features of a fingerprint.
- **End-to-End Training:** Built using the TensorFlow/Keras functional API for high performance.

## 🛠️ Technology Stack
- **Framework:** TensorFlow / Keras
- **Image Processing:** OpenCV (`cv2`)
- **Data Science:** NumPy, Scikit-Learn (for data splitting)
- **Visualization:** Matplotlib

## 📊 Dataset
This project utilizes the **SOCOFing (Sokoto Coventry Fingerprint) dataset** sourced from **Kaggle**. 
- **Description:** A corpus of 6,000 fingerprint images from 600 African subjects.
- **Modifications:** The project specifically processes the "Real" fingerprint images, applying normalization and spatial filtering to prepare them for neural network training.

## 🤖 Model Architecture

The model consists of:
1. **Encoder:** Three Convolutional layers with MaxPooling to reduce spatial dimensions from 128x128 down to 16x16.
2. **Bottleneck:** A 128-unit "latent_space" layer.
3. **Decoder:** Symmetric UpSampling and Convolutional layers to reconstruct the image back to its original 128x128 resolution.

## 🚀 How to Use
1. **Clone the repo:**
   ```bash
   git clone [https://github.com/YOUR_USERNAME/Fingerprint-Autoencoder-Reconstruction.git](https://github.com/YOUR_USERNAME/Fingerprint-Autoencoder-Reconstruction.git)
   Install Requirements:

Bash
pip install tensorflow opencv-python numpy scikit-learn matplotlib
Run the Training Script:
Update the path variable in 006.py to point to your SOCOFing directory and run:

Bash
python 006.py
📈 Goals & Future Scope
Image De-noising: Training the model to remove background noise or scanner artifacts.

Latent Matching: Using the 128-bit embeddings for fast biometric searching.

Synthetic Generation: Expanding the decoder to generate synthetic fingerprint patterns.


---

### Technical Highlights for your 7th Semester:
* **Image Enhancement:** Your use of `cv2.equalizeHist` is a great talking point for your project viva; it shows you understand that biometric systems need high contrast to identify ridges clearly.
* **Autoencoder Logic:** You are using the **Functional API** (`layers.Input`, etc.) rather than a simple `Sequential` model. This is more advanced and allows you to name specific layers like "latent_space" for easier feature extraction later.
* **Normalization:** Dividing by `255.0` is critical for neural network convergence, showing strong foundational knowledge in Deep Learning.

Since you are using a local path in your code (`C:\Users\Dell\...`), remember to mention in your GitHub instructions that others will need to update that path to run the code on their own machines!
