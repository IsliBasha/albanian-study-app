# Albanian AI Study Companion

Desktop study app for Albanian students — upload a PDF, get flashcards, take quizzes, and ask an AI tutor for step-by-step explanations.

## Stack

- **Frontend** — PyQt6 desktop UI (Albanian/English toggle)
- **Backend** — FastAPI REST API
- **AI** — Claude (Anthropic) for card generation, quiz grading, and tutoring
- **Database** — SQLite via SQLAlchemy
- **PDF parsing** — PyMuPDF + pdfplumber + Tesseract OCR

## Features

- Upload PDFs → auto-generate flashcards and multiple-choice quizzes
- Step-by-step AI tutor explanations for wrong answers
- Analytics dashboard (score trends, weak topics)
- Albanian / English UI toggle

## Setup

```bash
cp .env.example .env  # add your ANTHROPIC_API_KEY
pip install -r requirements.txt
python main.py
```

The FastAPI backend starts automatically on `APP_PORT` (default 8765).
