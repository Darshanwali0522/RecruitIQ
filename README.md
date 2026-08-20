# RecruitIQ - AI Candidate Screening Platform

**RecruitIQ** is an AI-driven candidate screening system that parses resumes, extracts relevant skills and experience, evaluates candidate-job compatibility, and generates intelligent rankings to streamline the recruitment process.

---

## 🚀 Features

- **📄 Automated CV Parsing**: Extracts plain text from candidate PDF resumes using `pdfplumber`.
- **🧠 AI Job Description Summarization**: Leverages lightweight LLM models (e.g. Gemma 2B via Ollama / AIML API) to extract key qualifications, required skills, and responsibilities.
- **📊 Compatibility Scoring & Ranking**: Employs TF-IDF Vectorization and Cosine Similarity to calculate candidate-job match percentages.
- **📝 Intelligent Cover Letter Generation**: Generates custom, high-quality cover letters tailored to specific job roles and candidate backgrounds.
- **🌐 Interactive Streamlit Web Interface**: Provides recruiters and job seekers with a clean, responsive dashboard for uploading CVs, reviewing compatibility scores, and viewing recruitment analytics.
- **📅 Automated Interview Scheduling**: Automatically drafts and schedules interview invitations for candidates meeting eligibility score thresholds.

---

## 🛠️ Project Structure

```text
RecruitIQ/
├── data/
│   ├── job_description.csv     # Job descriptions dataset
│   └── jd_summaries.json      # Pre-computed AI job description summaries
├── scripts/
│   ├── app.py                  # Main Streamlit web application
│   ├── index.py                # Standalone Web Dashboard
│   ├── job_screening.py        # Core batch processing & candidate matching engine
│   ├── resume_analyzer.py      # AI resume analysis module
│   ├── resume_analyzer_app.py  # Standalone Resume Analyzer Streamlit app
│   ├── generate_cover_letter.py# AIML API Cover Letter Generator
│   ├── cover_letter_generator.py# Flan-T5 Cover Letter Generator
│   ├── precompute_summaries.py # Precomputes AI summaries for job descriptions
│   └── style.css               # Custom UI styling for Streamlit apps
├── .gitignore                  # Git ignore rules
├── LICENSE                     # Project License
├── requirements.txt            # Python dependencies
└── README.md                   # Project documentation
```

---

## 💻 Quick Start

### 1. Prerequisites
Ensure you have Python 3.9+ installed on your system.

### 2. Installation
Clone the repository and install the required dependencies:

```bash
git clone https://github.com/Darshanwali0522/RecruitIQ.git
cd RecruitIQ
pip install -r requirements.txt
```

### 3. Running the Streamlit Web Application
Launch the RecruitIQ interactive dashboard:

```bash
streamlit run scripts/app.py
```

### 4. Running Batch Candidate Screening
Execute batch candidate-to-job matching:

```bash
python scripts/job_screening.py
```

---

## 🔑 Environment Variables

Create a `.env` file in the root directory for sensitive configuration keys:

```env
AIML_API_KEY=your_aiml_api_key_here
EMAIL_USER=your_email@gmail.com
EMAIL_PASS=your_email_password
```

---

## 📜 License

Distributed under the MIT License. See `LICENSE` for details.
