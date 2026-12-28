# AI Career Copilot 🚀

An AI-powered resume analyzer developed as part of the **ApnoAI Internship Program**. This project uses Google's Gemini API to analyze resumes against job descriptions and provide actionable career feedback.

## 🌐 Live Demo

[**Try AI Career Copilot**](https://ai-career-copilot-lime-pi.vercel.app/)

## 📌 Internship Task

- **Program:** ApnoAI Internship
- **Task:** AI Career Copilot — Engineer Your First LLM Product
- **Project Type:** AI-Powered Web Application

## ✨ Features

- **ATS Compatibility Score:** Evaluates how well a resume matches a job description.
- **Strength Analysis:** Identifies relevant skills and strengths.
- **Missing Keywords:** Highlights important keywords missing from the resume.
- **Improvement Suggestions:** Provides practical recommendations to improve the resume.
- **AI-Powered Feedback:** Generates personalized analysis using Google's Gemini API.

## 🛠️ Technologies Used

- HTML
- CSS
- JavaScript
- Google Gemini API
- Vercel

## ⚙️ How It Works

1. Paste your complete resume text.
2. Enter the target job description.
3. Click the **Analyze Resume** button.
4. The Gemini API processes the information.
5. Review your ATS score, strengths, missing keywords, and improvement suggestions.

## 🏗️ Project Structure

```text
ai-career-copilot/
│
├── index.html
│
└── api/
    └── analyze.js
```

## 🔐 API Configuration

The application uses the Gemini API through a backend endpoint to keep the API key secure.

For local development:

1. Clone this repository.
2. Configure the `GEMINI_API_KEY` environment variable with your Google AI Studio API key.
3. Install and configure Vercel CLI.
4. Run the application using:

```bash
vercel dev
```

**Security:** Never expose your API key in frontend code or upload it to GitHub.

## 🎯 Project Objective

The goal of this project is to demonstrate how Large Language Models (LLMs) can be integrated into a practical web application to help job seekers evaluate and improve their resumes according to specific job requirements.

## 👨‍💻 Developer

**Mohammed Imran**

B.Tech CSE (AI & ML) Student  
Veer Surendra Sai University of Technology (VSSUT), Burla

**Internship:** ApnoAI

---

*Developed as part of the ApnoAI Internship Program.*

