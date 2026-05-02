Artificial Neural Network-Based CVD Detection and Classification Using ECG Signal Image Analysis

A simple Flask-based web application that detects heart conditions from ECG images using feature-Based-Artificial Neural Network.

What’s Included:
train_model.py: Trains ANN model and save it
predict.py: Loads model and performs predictions
app.py: Flask web app 
templates: index.html ,login.html,register.html
datasets: ECG image dataset (4 categories)
model: Stores trained model in this folder
uploads: Stores uploaded images in this folder
requirements.txt: Dependencies are included here

Dataset Structure:
datasets
    normal
    mi
    hmi
   abnormalheartbeat

Setup Instructions:
1. Extract the project zip file.
2. Create virtual environment:
   python -m venv venv
   venv\Scripts\activate
3. Install dependencies:
   pip install -r requirements.txt
4. Train the model:
   python train_model.py
5. Run the app:
   python app.py
   Open http://127.0.0.1:5000

How It Works:
 Upload ECG image
 Preprocessing (grayscale, resize, normalize)
 Feature extraction (mean, std, skewness, kurtosis, FFT)
 ANN predicts class
 Results displayed
