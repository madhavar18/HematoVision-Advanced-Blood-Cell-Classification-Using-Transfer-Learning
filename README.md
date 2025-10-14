# HematoVision-Advanced-Blood-Cell-Classification-Using-Transfer-Learning

Overview
Hematovision is a deep learning project that classifies blood cell images into four categories—eosinophil, lymphocyte, monocyte, and neutrophil—using a pre-trained ResNet50 model with class-weighted training to address dataset imbalance. Deployed via a Flask web application, it offers a user-friendly interface for healthcare professionals to upload images and receive real-time predictions, enhancing diagnostic accuracy and accessibility.
Features

Accurate classification of blood cell types with over 90% accuracy.
Class-weighted training to handle imbalanced datasets.
Intuitive web interface with "About" and "Prediction" pages.
Real-time prediction with image display and result output.

Installation
Prerequisites

Python 3.8+
Required libraries: tensorflow, keras, flask, numpy, pillow
GPU support (optional but recommended)

Setup

Clone the repository:
bashgit clone https://github.com/your-username/hematovision.git
cd hematovision

Create a virtual environment and activate it:
bashpython -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

Install dependencies:
bashpip install -r requirements.txt

Place the trained model file Blood Cell_TL_weighted.h5 in the project root.

Project Structure
text hematovision/
│   app.py            # Flask application
│   HematovisionResNetModel.h5  # Trained model
│   requirements.txt  # Dependencies
│
├── static/
│   └── images/       # Folder for uploaded images
│
└── templates/
    ├── index.html    # About page
    └── prediction.html  # Prediction page
    
Usage

Run the Flask app:
bashpython app.py

Open a browser and go to http://127.0.0.1:5000/.
Navigate to the "Prediction" page, upload a blood cell image, and click "Predict" to see the result.

Development

Model Training: The ResNet50 model was trained with class weights on a dataset of labeled blood cell images. See the training script (available on request) for details.
Contributions: Fork the repository, create a branch, and submit pull requests for enhancements.
