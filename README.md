ReviewScan: ML-Powered Fake Review Detector

A full-stack web app that classifies product reviews as fake or genuine, built using a dataset of about 1 million reviews.

Features
Fake and genuine probabilities with a confidence score
Suspicious signals and feature importance
Dashboard with three sections: Analyze, History and Insights
Model
Algorithms: Random Forest and Logistic Regression
Inputs: star rating, helpful votes, total votes, verified purchase status, helpful vote ratio and product category
Preprocessing: helpful vote ratio calculation and categorical encoding
Tech stack
Layer	Tools
Backend	Python, FastAPI, Scikit-learn, Pandas, NumPy
Frontend	React, Vite
Model storage	Pickle (model.pkl)
Run locally

Backend (Git Bash on Windows)

bash
git clone https://github.com/gajbhiyerucha00/Fake_review_detector.git
cd Fake_review_detector/backend
python -m venv venv
source venv/Scripts/activate
pip install -r requirements.txt
uvicorn main:app --reload

Frontend (in a second terminal, from the project root)

bash
cd frontend
npm install
npm run dev
