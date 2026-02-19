# Crop Recommendation System

## Project Overview

The Crop Recommendation System is a Machine Learning based project that suggests the most suitable crop to grow based on soil and environmental conditions.

The system analyzes different parameters such as soil nutrients and weather conditions and predicts the best crop for maximum productivity.

This project was developed as part of a hackathon to help farmers make better agricultural decisions using technology.


## Problem Statement

Farmers often struggle to decide which crop is best suited for their land due to lack of proper guidance and scientific analysis.

This system solves the problem by providing crop recommendations based on data-driven predictions.


## Features

- Takes soil and environmental inputs
- Predicts the most suitable crop
- Simple and user-friendly interface
- Fast and accurate predictions
- Helps improve crop yield and decision making


## Input Parameters

The system uses the following inputs:

- Nitrogen (N)
- Phosphorus (P)
- Potassium (K)
- Temperature
- Humidity
- pH value
- Rainfall


## Technologies Used

- Python
- Machine Learning
- Pandas
- NumPy
- Scikit-learn
- Flask (if web application is used)
- HTML, CSS (for frontend)


## Project Structure

```
Crop-Recommendation-System/
├── dataset/
│   └── crop_data.csv
├── model_training.ipynb
├── app.py
├── templates/
│   └── index.html
├── static/
├── requirements.txt
└── README.md
```


## How It Works

1. The dataset is collected with soil and weather parameters.
2. Data is cleaned and preprocessed.
3. A Machine Learning model is trained using the dataset.
4. The trained model predicts the best crop based on user input.
5. The result is displayed to the user.


## Installation

Clone the repository:

```
git clone <repository-link>
cd Crop-Recommendation-System
```

Install required dependencies:

```
pip install -r requirements.txt
```


## How to Run

If it is a web application:

```
python app.py
```

Then open the browser and go to:

```
http://127.0.0.1:5000/
```


## Future Improvements

- Add fertilizer recommendation
- Add weather API integration
- Improve prediction accuracy
- Deploy the system on cloud platform
- Add regional language support


## Author

Developed as a Hackathon project to support smart agriculture using Machine Learning.
