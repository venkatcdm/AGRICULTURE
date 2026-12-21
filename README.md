# Smart Agriculture Assistant

> **Team project (forked).** Built by a student team. This repository is a fork kept in my portfolio. I contributed the crop and fertilizer recommendation models in `pyserver/`.

An AI-powered agriculture assistant with three parts: **crop recommendation** from soil and climate conditions, **fertilizer recommendation**, and **plant disease detection** from leaf images. It has a React web frontend.

## Features

- **Crop recommendation**: an XGBoost classifier on 7 numeric inputs (N, P, K, temperature, humidity, pH, rainfall).
- **Fertilizer recommendation**: an SVM classifier on 8 inputs (6 numeric, 2 categorical).
- **Plant disease detection**: a Flask API that classifies an uploaded leaf image with a Keras CNN (224×224 input) and returns the disease plus suggested treatment steps.
- **React frontend**: Home, About, Services and Crop Recommendation pages with responsive styling.

## Tech Stack

| Area | Technologies |
|---|---|
| Frontend | React 18, React Router, Tailwind CSS, Framer Motion |
| ML models | Python, scikit-learn, XGBoost, pandas, Jupyter |
| Disease API | Flask, Flask-CORS, TensorFlow/Keras, Pillow |

## Project Structure

```
AGRICULTURE/
├── frontend/                       # React app (Home, About, Services, Crop_recommend pages)
├── pyserver/
│   ├── crop.ipynb                  # crop recommendation model (XGBoost)
│   ├── crop.pkl
│   ├── Crop_recommendation.csv
│   ├── fertilizer.ipynb            # fertilizer recommendation model (SVM)
│   ├── fertilizer.pkl
│   └── Fertilizer Prediction.csv
└── plant/
    ├── app.py                      # Flask disease-prediction API (POST /predict)
    ├── App.js / App.css            # React upload component
    └── class_indices.json          # class index → disease label
```

## How to Run

**Frontend**

```bash
cd frontend
npm install
npm start            # http://localhost:3000
```

**Plant disease API.** The trained model file `plant_disease_prediction_model.h5` is not included in this repository. Place it, together with `class_indices.json`, in `plant/trained_model/`. Then run:

```bash
pip install flask flask-cors tensorflow pillow numpy
cd plant
python app.py        # http://127.0.0.1:5000/predict
```

**Crop and fertilizer models:** open the notebooks in `pyserver/` with Jupyter (requires `pandas scikit-learn xgboost`).

## Results

As recorded in the notebooks:

| Model | Test accuracy |
|---|---|
| Crop recommendation (XGBoost) | 99.09% |
| Fertilizer recommendation (SVM) | 90.00% (training: 100%) |

## Author

**Venkat Chidambaram** - AIOps Engineer at ManpowerGroup · B.Tech in Artificial Intelligence (2022-2026)

- GitHub: [@venkatcdm](https://github.com/venkatcdm)
- LinkedIn: [venkat-chidambaram](https://www.linkedin.com/in/venkat-chidambaram-95685a257/)

Credit to the original team members who built this project together.
