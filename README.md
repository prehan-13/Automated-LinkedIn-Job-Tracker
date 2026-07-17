# 💼 Automated LinkedIn Job Tracker

![n8n](https://img.shields.io/badge/n8n-Workflow%20Automation-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Google-Gemini-4285F4?style=for-the-badge&logo=google&logoColor=white)
![Google Sheets](https://img.shields.io/badge/Google-Sheets-34A853?style=for-the-badge&logo=googlesheets&logoColor=white)
![RSS Feed](https://img.shields.io/badge/RSS-Feed-orange?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

</p>

> **An AI-powered n8n workflow that automatically tracks LinkedIn job postings, extracts technical skills using Google Gemini, generates personalized cover letters, and logs everything into Google Sheets.**

Designed to streamline the job application process by eliminating repetitive manual work while keeping all opportunities organized in one place.

---

# 📖 Overview

Searching for relevant job opportunities often involves manually reviewing job descriptions, identifying required skills, tailoring cover letters, and maintaining spreadsheets for tracking applications.

This workflow automates the entire process using **n8n**, **Google Gemini**, **RSS feeds**, and **Google Sheets**.

Whenever a new LinkedIn job posting appears in the configured RSS feed, the workflow automatically:

- Fetches the latest job posting
- Extracts the job description
- Identifies technical skills and requirements
- Generates a personalized cover letter
- Stores all structured information in Google Sheets

The result is a centralized, AI-assisted job tracking system that saves time and improves application readiness.

---

# ✨ Core Features

- 🤖 AI-powered job analysis using Google Gemini
- 📑 Automatic technical skill extraction
- ✍️ Personalized cover letter generation
- 📊 Google Sheets-based job tracking
- 🔄 Scheduled execution using n8n Schedule Trigger
- 📰 LinkedIn job monitoring through RSS feeds
- 📦 Structured JSON outputs using Output Parser
- ⚡ Fully automated end-to-end workflow
- 🎯 Easily customizable prompts for different job types

---

# 🏗 System Architecture

```
                Schedule Trigger
                        │
                        ▼
             LinkedIn RSS Feed Reader
                        │
                        ▼
              Google Gemini (LLM)
                        │
         Structured Output Parser
                        │
                        ▼
               Google Sheets Database
```

---

# ⚙ Workflow Breakdown

### Step 1 — Scheduled Execution

The workflow automatically runs on a predefined schedule (e.g., every day at 10:00 AM).

---

### Step 2 — Fetch Latest Job Listings

The RSS Feed node retrieves the newest LinkedIn job postings from the configured feed.

---

### Step 3 — AI Job Analysis

Google Gemini analyzes each job posting to identify:

- Required technical skills
- Programming languages
- Frameworks
- Tools
- Key responsibilities
- Desired qualifications

---

### Step 4 — Cover Letter Generation

Using prompt engineering, Gemini creates a personalized cover letter tailored to the specific company and role.

Each cover letter includes:

- Professional introduction
- Relevant technical strengths
- Alignment with job requirements
- Enthusiastic closing

---

### Step 5 — Store Structured Data

The workflow appends the processed information into Google Sheets, including:

- Job Title
- Job Link
- Publication Date
- Job Description
- Extracted Skills
- Generated Cover Letter

This creates a searchable and organized database of job opportunities.

---

# 🛠 Tech Stack

| Layer | Technology |
|--------|------------|
| Workflow Automation | n8n |
| AI Model | Google Gemini |
| Data Source | LinkedIn RSS Feed |
| Data Storage | Google Sheets |
| AI Prompting | Prompt Engineering |
| Output Formatting | Structured Output Parser |
| Scheduler | n8n Schedule Trigger |

---

# 📂 Repository Structure

```
Automated-LinkedIn-Job-Tracker/

│
├── workflow/
│     └── linkedin-job-tracker.json
│
├── images/
│     └── workflow.png
│
├── README.md
│
└── .gitignore
```

---

## 📷 Workflow

The complete automation workflow implemented in n8n.

<p align="center">
  <img src="./images/workflow.png" alt="Workflow Architecture" width="100%">
</p>

---

# 🚀 Getting Started

## 1. Import Workflow

Import `workflow/linkedin-job-tracker.json` into your n8n instance.

---

## 2. Configure Credentials

Create your own credentials for:

- Google Gemini API
- Google Sheets OAuth
- LinkedIn RSS Feed

---

## 3. Configure Google Sheet

Create a spreadsheet with the following columns:

- Title
- Link
- Published Date
- About Company & Job Description
- Skills
- Cover Letter

---

## 4. Configure RSS Feed

Replace the RSS Feed URL with your own LinkedIn job search feed.

---

## 5. Execute

Run the workflow manually or wait for the scheduled trigger.

The workflow will automatically:

- Fetch new jobs
- Analyze requirements
- Generate cover letters
- Update Google Sheets

---

# 🔒 Security

For security reasons, this repository intentionally excludes:

- API Keys
- OAuth Credentials
- Google Sheet IDs
- Personal Account IDs
- Authentication Tokens

After importing the workflow, simply connect your own credentials to begin using it.

---

# 💡 Why This Project?

This project demonstrates practical implementation of:

- AI Workflow Automation
- Large Language Model Integration
- Prompt Engineering
- AI-Assisted Job Search
- Structured Data Extraction
- Google Workspace Integration
- Workflow Orchestration
- Low-Code Automation

Rather than functioning as a simple automation, this workflow showcases how modern AI systems can automate repetitive job application tasks while maintaining structured, high-quality outputs.

---

# 🔮 Future Improvements

- Resume matching against job descriptions
- ATS compatibility scoring
- Skill gap analysis
- Duplicate job detection
- Automatic email notifications
- Notion/Airtable integration
- Job recommendation engine
- Multi-LLM support
- Application status tracking
- Interview preparation using AI

---

# 🤝 Contributing

Contributions, improvements, and suggestions are always welcome.

If you discover a bug or have ideas for enhancing the workflow, feel free to open an issue or submit a pull request.

---

# 📄 License

This project is licensed under the MIT License.

---

# 👨‍💻 Author

**Prehan Shah**

Engineering Student | AI • Agentic AI • LLMs • Full-Stack Development • Workflow Automation

If you found this project useful, consider giving it a ⭐ to support the project.
