<div align="center">

# Fake News Detection System

A Django web application that classifies news articles as **REAL** or **FAKE** using deep learning ensemble models, word-level linguistic analysis, prediction history tracking, and an admin approval & monitoring dashboard.

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-4.2-092E20?style=flat-square&logo=django&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.3-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-2.4-D00000?style=flat-square&logo=keras&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-0.23-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)

</div>

## Key Features

- **User Registration & Approval Workflow** — Users register with profile details and gain access once approved by an administrator.
- **Ensemble News Classification** — Preprocesses submitted headlines and article content using a Keras tokenizer, extracts features with a news characterizer model, and combines predictions from the ensemble coordinator and truth predictor models.
- **Word-Level Linguistic Analysis** — Highlights suspect words/patterns inside the analyzed article text.
- **Prediction History** — Persists every analyzed article, verdict (`REAL`/`FAKE`), confidence score, and timestamp per user.
- **Admin Console & Audit Logs** — Manage pending/accepted/rejected users, inspect AI audit logs, view evaluation graphs/metrics, and export reports.

## Project Structure

```text
FAKE-NEWS/
├── fake_news/          # Django project settings, URL routing, WSGI/ASGI
├── mains/              # Public landing, about, and informational views
├── users/              # User registration, login, prediction, and history
├── admins/             # Admin login, user approval, analytics, logs, and export
├── assets/             # HTML templates and static CSS/JS/image assets
├── dataset/            # Dataset files
├── media/              # Uploaded user profile images
├── manage.py           # Django management entrypoint
└── requirements.txt    # Python dependencies
```

## Getting Started

### 1. Create and activate a virtual environment

```bash
python -m venv venv
# Windows
venv\Scripts\activate
# macOS / Linux
source venv/bin/activate
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
pip install django==4.2
```

### 3. Run migrations and start the server

```bash
python manage.py migrate
python manage.py runserver
```

Open **http://127.0.0.1:8000/** in your browser.

## Notes

- Pre-trained model artifacts (`tokenizer`, `news_characterizer`, `ensemble_coordinator`, and optional `truth_predictor`) must be available at the paths configured in `users/views.py` for live inference; otherwise the app gracefully displays an offline notice.
- This project uses legacy dependency pins (`tensorflow==2.3.0`, `keras==2.4.3`, `numpy==1.19.2`) in `requirements.txt` — Python 3.8 is recommended if reproducing the exact environment.
