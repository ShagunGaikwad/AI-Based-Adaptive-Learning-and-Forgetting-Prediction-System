# AI-Based Adaptive Learning and Forgetting Prediction System

An intelligent learning platform that uses Machine Learning to predict when a student is likely to forget a topic and recommends the optimal time for revision. The system helps students improve long-term retention through adaptive learning techniques.

## Features

- Forgetting Curve Prediction using Machine Learning
- Personalized Revision Timer
- Adaptive Learning Path
- Document Upload & Processing
- Quiz Generation
- Progress Tracking
- User Dashboard

## Tech Stack

- **Backend**: Python, Flask
- **Machine Learning**: Scikit-learn, Joblib
- **Frontend**: HTML, CSS, JavaScript
- **Database**: SQLite
- **Other**: PDF processing, Adaptive algorithms

## Project Structure
├── app.py                 # Main Flask application

├── models.py              # Database models

├── predictor.py           # Forgetting prediction logic

├── quiz_generator.py      # Quiz generation module

├── summarizer.py          # Document summarization

├── pdf_utils.py           # PDF handling utilities

├── config.py              # Configuration settings

├── db_init.py             # Database initialization

├── best_model.pkl         # Trained ML model

├── requirements.txt       # Project dependencies

├── static/                # CSS, JS, and static assets

└── templates/             # HTML templates

