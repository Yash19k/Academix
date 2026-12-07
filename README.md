# Academix

Academix is a Flask-based e-learning platform for students and faculty. It combines courses, video lessons, quizzes and certificates with AI-powered tools (career recommendations, an ATS resume checker and a study chatbot) built on Google Gemini.

## Features

**Learning**
- Course catalog, enrollment and course detail pages
- Chapter-wise video lessons and PDF notes
- Lesson completion tracking and module quizzes with results
- Downloadable course completion certificates
- Leaderboard

**AI tools (Google Gemini)**
- **ATS checker**: upload a resume (PDF/DOCX) and get an ATS-style score and feedback
- **AI recommendations**: personalised course/career suggestions
- **Chatbot**: study assistant with saved, deletable and downloadable chat history

**Community & careers**
- Ask-a-doubt flow with student-faculty chat and notifications
- Internship listings, including course-linked internships
- Student profile page and mentor dashboard
- Admin panel

## Tech stack

| Layer | Technology |
|---|---|
| Backend | Python, Flask |
| Database | MySQL (`mysql-connector-python`) |
| AI | Google Gemini (`google-generativeai`) |
| Files | `pdfplumber`, `python-docx` |
| Frontend | Jinja2 templates, HTML, CSS, JavaScript |

## Project structure

```
app.py            Flask app and all routes
db.py             MySQL connection helper
student_db.sql    Database schema and seed data
templates/        Jinja2 HTML templates
static/           CSS, course videos, notes and uploads
```

## Getting started

1. **Clone and install**
   ```bash
   git clone https://github.com/Yash19k/Academix.git
   cd Academix
   python -m venv venv
   venv\Scripts\activate        # macOS/Linux: source venv/bin/activate
   pip install -r requirements.txt
   ```

2. **Create the database**: import `student_db.sql` into MySQL (e.g. with phpMyAdmin or):
   ```bash
   mysql -u root -p < student_db.sql
   ```

3. **Configure environment**: copy `.env.example` to `.env` and fill in:
   | Variable | Description |
   |---|---|
   | `GEMINI_API_KEY` | API key from [Google AI Studio](https://aistudio.google.com/) |
   | `FLASK_SECRET_KEY` | Any long random string |
   | `DB_HOST`, `DB_USER`, `DB_PASSWORD`, `DB_NAME` | MySQL connection (defaults: `localhost`, `root`, empty, `student_db`) |

4. **Run**
   ```bash
   python app.py
   ```
   Open `http://127.0.0.1:5000`.
