# FinVise AI - Personal Finance Advisor

> **An AI-powered personal finance management platform built for Indian users — with smart budget tracking, SIP wealth simulation, 50-30-20 rule analysis, and Google Gemini AI integration.**

[![HTML5](https://img.shields.io/badge/Frontend-HTML5%20%2F%20CSS3%20%2F%20JavaScript-orange.svg)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![Chart.js](https://img.shields.io/badge/Charts-Chart.js-ff6384.svg)](https://www.chartjs.org/)
[![AI Engine](https://img.shields.io/badge/AI-Google%20Gemini-blue.svg)](https://aistudio.google.com/)
[![Deployment](https://img.shields.io/badge/Deployed%20on-Netlify-00c7b7.svg)](https://chipper-toffee-138b1c.netlify.app)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

---

## Live Demo

**Live Website:** [https://chipper-toffee-138b1c.netlify.app](https://chipper-toffee-138b1c.netlify.app)

> Works on Mobile, Tablet, and Laptop — no installation needed. Just open in any browser.

---

## Project Overview

**FinVise AI** is a clean, modern personal finance advisor designed specifically for Indian economic workflows and spending habits. It helps individuals and families to:

- Record their monthly take-home salary
- Track expenses across common Indian categories (rent, groceries, UPI payments, EMIs, education, etc.)
- Evaluate financial health against the **50-30-20 Rule**
- Simulate long-term compound wealth growth using **SIP (Systematic Investment Plans)**
- Get **AI-generated personalized advice** powered by Google Gemini

The entire platform runs **client-side with zero external setup** — no login required, no data leaves your browser.

---

## Key Features

### 1. Ready-Made Life Situation Profiles (1-Click Load)

| Profile | Monthly Income | Focus |
|:---|:---|:---|
| Salaried Professional | Rs. 85,000 | EMI management, Mutual Funds, disciplined SIP |
| College Student | Rs. 15,000 | Pocket money budgeting, micro-investing (Rs. 500 SIP) |
| Freelancer | Rs. 60,000 | Irregular income planning, 6-month runway buffer |
| Household Manager | Rs. 1,20,000 | Family budget, school fees, medical safety net |

### 2. Easy Monthly Money Calculator

- Enter your monthly salary (in-hand / take-home)
- Record all expenses: rent, groceries, transport, mobile bill, dining, entertainment, EMI, education, medical, savings
- Instant live calculation of remaining balance and savings rate

### 3. Live Financial Health and 50-30-20 Rule Engine

- **Needs (Target 50% or less):** Rent, utilities, groceries, transport
- **Wants (Target 30% or less):** Outings, shopping, dining out
- **Savings (Target 20% or more):** SIP, liquid funds, emergency fund
- **Health Score:** Real-time score out of 100 with actionable feedback
- **Visual bar chart** showing your spending breakdown by category

### 4. SIP and Compound Interest Wealth Simulator

- Interactive investment slider
- Compound growth projections over 1, 3, 5, and 10 years
- Based on historical Nifty 50 average returns (12% per year)
- Automated **6-Month Emergency Runway** safety calculator

### 5. AI Budget Plan — Powered by Google Gemini

| Section | What You Get |
|:---|:---|
| Customized Budget Plan | Month-by-month income vs expense breakdown |
| Saving Suggestions | Specific tips to cut costs and save more |
| India-Specific Wealth Strategy | Tax saving (80C), ELSS, PPF, NPS guidance |
| Monthly Financial Executive Summary | One-page summary of your complete financial picture |

### 6. Privacy by Design

- No login required — no accounts, no passwords
- No credit card or bank data ever collected
- All records stored only in your browser's local storage
- Nothing is sent to any server (unless you enable Gemini AI)

---

## Technology Stack

| Layer | Technology |
|:---|:---|
| Frontend | HTML5, CSS3, Vanilla JavaScript (ES6+) |
| Charts | Chart.js (via CDN) |
| AI Advisor | Google Gemini REST API (gemini-1.5-flash) |
| Data Storage | Browser LocalStorage |
| Deployment | Netlify (Static Hosting) |
| Backend (optional) | Python 3 / Flask (server.py) |
| Database (optional) | SQLite (finvise.db) |

---

## Project Structure

```
Personal-Finance-Advisor-Bot/
|
|-- index.html                    # Main self-contained web app
|-- style.css                     # Standalone stylesheet
|-- app.js                        # Standalone JavaScript
|-- server.py                     # Optional Flask backend
|-- README.md                     # This file
|
|-- FinVise_AI_Project_Presentation.pptx    # PowerPoint (7 slides)
|-- presentation_viewer.html                # Browser slide viewer
|
|-- documentation/
|   |-- FinVise_AI_Documentation.docx       # Full MS Word project report
|   |-- architecture.md                     # System architecture
|   |-- workflow.md                         # User workflow and data flow
|   |-- features.md                         # Feature specifications
|   |-- USER_GUIDE.md                       # Step-by-step user guide
|   |-- screenshots/                        # Live UI screenshots
|       |-- 01_hero_landing.jpg
|       |-- 02_life_situation_profiles.jpg
|       |-- 03_budget_calculator.jpg
|       |-- 04_financial_health_dashboard.jpg
|       |-- 05_sip_wealth_simulator.png
```

---

## Quick Start

### Option 1 — Use the Live Site (Easiest)

Just open: **[https://chipper-toffee-138b1c.netlify.app](https://chipper-toffee-138b1c.netlify.app)**

No download, no setup needed. Works on all devices.

### Option 2 — Run Locally (Offline)

```bash
git clone https://github.com/tarunchavan2501-source/Personal-Finance-Advisor-Bot.git
cd Personal-Finance-Advisor-Bot
# Just open index.html in any browser — no server needed
```

### Option 3 — Run with Flask Backend

```bash
pip install flask flask-cors
python server.py
# Open http://127.0.0.1:5000 in your browser
```

---

## Documentation

| Document | Description |
|:---|:---|
| [Full Project Report (Word)](documentation/FinVise_AI_Documentation.docx) | Complete MS Word documentation — 17 sections |
| [System Architecture](documentation/architecture.md) | Architecture diagram and design decisions |
| [User Workflow](documentation/workflow.md) | Step-by-step user journey and data flow |
| [Feature Specifications](documentation/features.md) | All 8 features with detailed specs |
| [User Guide](documentation/USER_GUIDE.md) | How to use FinVise AI — for beginners |
| [Screenshots](documentation/screenshots/) | 5 live UI screenshots |

---

## Target Users

| User Type | Age Group | Main Benefit |
|:---|:---|:---|
| Salaried professionals | 25-40 years | EMI planning and investment tracking |
| College students | 18-24 years | Pocket money management and saving habits |
| Freelancers | 25-45 years | Irregular income management and tax planning |
| Homemakers | 30-50 years | Family budget planning and goal tracking |
| First-time earners | 22-28 years | Building financial discipline from day one |

---

## How to Enable AI Advice (Free)

1. Go to [https://aistudio.google.com/](https://aistudio.google.com/) — it is free
2. Click **"Get API Key"** and copy your key
3. On the FinVise AI website, click **"Gemini Key"** in the top navigation
4. Paste your API key and click Save
5. Click **"Generate AI financial plan"** to get personalised recommendations

---

## Financial and Legal Disclaimer

> **IMPORTANT:** FinVise AI provides automated financial summaries and AI-generated educational budgeting recommendations based solely on user-entered data. It is **not** a bank, registered financial planner, tax consultant, or licensed investment advisor. All investment and financial decisions should be verified with qualified professionals.

---

## License

This project is licensed under the **MIT License** — free to use, modify, and distribute with attribution.

---

## Author

**Tarun Chavan**
- GitHub: [@tarunchavan2501-source](https://github.com/tarunchavan2501-source)
- Live Project: [https://chipper-toffee-138b1c.netlify.app](https://chipper-toffee-138b1c.netlify.app)
