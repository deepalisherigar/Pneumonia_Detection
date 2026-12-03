Pneumonia Detection Using Deep Learning and Transfer Learning

Project Overview

This project focuses on detecting pneumonia from pediatric chest X-ray images using deep learning techniques. It explores Convolutional Neural Networks (CNN) and Transfer Learning approaches for medical image classification.

The system aims to classify chest X-ray images into Normal and Pneumonia categories. It also provides interactive web interfaces for image analysis, prediction visualization, and model interpretation.

Key Features

- Automated pneumonia detection using chest X-ray images.
- CNN-based image classification.
- Transfer Learning for feature extraction and classification.
- Interactive Streamlit clinical dashboard.
- Grad-CAM attention heatmap visualization.
- Adjustable classification threshold.
- Patient demographic inputs.
- Printable prediction reports.
- Lightweight Python web application.

Technologies Used

- Python
- TensorFlow
- Convolutional Neural Networks (CNN)
- Transfer Learning
- Streamlit
- Scikit-learn
- Pillow
- Matplotlib
- Google Colab

Project Structure

Pneumonia_Detection/
│
├── app.py
├── web_app.py
├── pneumonia.ipynb
├── requirements.txt
└── best_pneumonia_model.keras

Methodology

1. Data Preprocessing

Chest X-ray images are prepared for model training through image preprocessing and data augmentation techniques.

2. Convolutional Neural Network (CNN)

CNN is used to extract relevant visual features from chest X-ray images and classify them into Normal and Pneumonia categories.

3. Transfer Learning

Transfer Learning utilizes knowledge from a previously trained model to support the image classification task. It enables the reuse of learned image features for pneumonia detection.

4. Model Evaluation

The trained model is evaluated using performance metrics such as accuracy and ROC-AUC to assess its classification performance.

5. Model Interpretation

Grad-CAM visualization is used to highlight important regions of chest X-ray images that influence the model's predictions.

Model Performance

The trained model achieved the following results:

Metric| Result
Test Accuracy| 87.5%
ROC-AUC| 0.9371
Optimal Decision Threshold| 0.7414

The optimal classification threshold was determined using Youden's J index.

Installation and Execution

1. Clone the Repository

git clone https://github.com/deepalisherigar/Pneumonia_Detection.git

2. Navigate to the Project Directory

cd Pneumonia_Detection

3. Install Dependencies

pip install -r requirements.txt

4. Run the Streamlit Application

streamlit run app.py

Open the local URL displayed in the terminal, usually:

http://localhost:8501

Alternative: Run the Web Application

python web_app.py

Open:

http://localhost:5000

Project Objective

The primary objective of this project is to explore the application of deep learning and transfer learning in medical image analysis, particularly in detecting pneumonia-related patterns in pediatric chest X-ray images.

Disclaimer

This project is developed for educational and research purposes only. It is not intended to replace professional medical diagnosis or clinical judgment.

Author

Deepali Sherigar

GitHub: https://github.com/deepalisherigar
