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

## Screenshots

> **Hero Section — Landing Page**

![Hero Section](docs/screenshots/hero.png)

> **Budget Calculator — Monthly Numbers Entry**

![Budget Calculator](docs/screenshots/calculator.png)

> **Financial Health Dashboard — 50-30-20 Analysis**

![Financial Health Dashboard](docs/screenshots/dashboard.png)

> **SIP Wealth Simulator — Compound Growth Projection**

![SIP Simulator](docs/screenshots/sip_simulator.png)

> **Life Situation Profiles — 1-Click Load**

![Life Profiles](docs/screenshots/profiles.png)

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
- Instant live calculation of remaining balance

### 3. Live Financial Health and 50-30-20 Rule Engine

- **Needs (Target 50% or less):** Rent, utilities, groceries, transport
- **Wants (Target 30% or less):** Outings, shopping, dining out
- **Savings (Target 20% or more):** SIP, liquid funds, emergency fund
- **Health Score:** Real-time score out of 100 with actionable feedback
- **Visual pie chart** showing your budget breakdown

### 4. Detailed AI Budget Plan (4 Sections)

| Section | What You Get |
|:---|:---|
| Customized Budget Plan | Month-by-month income vs expense breakdown |
| Saving Suggestions | Specific tips to cut costs and save more |
| India-Specific Wealth Strategy | Tax saving (80C), ELSS, PPF, NPS guidance |
| Monthly Financial Executive Summary | One-page summary of your complete financial picture |

### 5. SIP and Compound Interest Wealth Simulator

- Interactive investment slider
- Compound growth projections over 1, 3, 5, and 10 years
- Based on historical Nifty 50 average returns (12% per year)
- Automated **6-Month Emergency Runway** safety calculator

### 6. Saved Monthly Snapshots and History

- Save any month's financial snapshot to browser local storage
- View and compare previous months anytime
- Zero data sharing — everything stays in your browser

### 7. Google Gemini AI Integration (Optional)

- Paste your free Google Gemini API key to unlock AI-generated personalized financial advice
- AI reads your actual numbers and gives specific recommendations
- Works without the API key too — offline calculations remain fully functional

### 8. Privacy by Design

- No login required
- No credit card or bank data
- All records stored only in your browser's local storage
- Nothing is ever sent to any external server (unless you enable Gemini AI)

---

## Technology Stack

| Layer | Technology |
|:---|:---|
| Frontend | HTML5, CSS3, Vanilla JavaScript (ES6+) |
| Charts | Chart.js (via CDN) |
| AI Advisor | Google Gemini REST API (gemini-1.5-flash) |
| Data Storage | Browser LocalStorage |
| Deployment | Netlify (Static Hosting) |
| Backend (optional) | Python 3 / Flask (server.py — for local testing) |
| Database (optional) | SQLite (finvise.db — for local backend) |

---

## Project Structure

```
finvise-ai/
|
|-- index.html                   # Main self-contained web app (CSS + JS inlined)
|-- style.css                    # Standalone stylesheet (reference copy)
|-- app.js                       # Standalone JavaScript (reference copy)
|-- server.py                    # Optional Flask backend server
|-- finvise.db                   # Optional SQLite database (local only)
|-- README.md                    # This documentation file
|
|-- FinVise_AI_Project_Presentation.pptx    # PowerPoint presentation (7 slides)
|-- presentation_viewer.html                # Browser-based slide viewer
|
|-- docs/
|   |-- architecture.md          # System architecture and design decisions
|   |-- workflow.md              # User workflow and data flow diagram
|   |-- features.md              # Detailed feature specifications
|   |-- screenshots/             # Project UI screenshots
|
|-- linkedin_assets/             # LinkedIn post images and content
```

---

## Quick Start

### Option 1 — Use the Live Site (Easiest)

Just open: **[https://chipper-toffee-138b1c.netlify.app](https://chipper-toffee-138b1c.netlify.app)**

No download, no setup needed.

### Option 2 — Run Locally (Offline)

1. Clone the repository:
   ```bash
   git clone https://github.com/tarunchavan2501-source/Personal-Finance-Advisor-Bot.git
   cd Personal-Finance-Advisor-Bot
   ```

2. Open `index.html` directly in any web browser:
   ```
   Chrome, Edge, Safari, or Firefox — just double-click the file
   ```

3. That is it. No server needed. No npm. No Python install.

### Option 3 — Run with Flask Backend (Advanced)

1. Install Python 3.10 or higher
2. Install dependencies:
   ```bash
   pip install flask flask-cors
   ```
3. Start the backend server:
   ```bash
   python server.py
   ```
4. Open your browser and go to: **`http://127.0.0.1:5000`**

---

## How to Enable AI Advice (Google Gemini)

1. Go to [https://aistudio.google.com/](https://aistudio.google.com/) — it is free
2. Click **"Get API Key"** and copy your key
3. On the FinVise AI website, scroll down to **"Gemini AI API Configuration"**
4. Paste your API key and click Save
5. Now click **"Get My AI Budget Plan"** to receive personalized recommendations

> Your API key is saved only in your browser. It is never sent to our servers.

---

## Detailed Documentation

- **System Architecture:** [docs/architecture.md](docs/architecture.md)
- **User Workflow:** [docs/workflow.md](docs/workflow.md)
- **Feature Specifications:** [docs/features.md](docs/features.md)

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

## Deployment Guide

### Deploy to Netlify (Recommended — Free)

1. Go to [https://app.netlify.com/drop](https://app.netlify.com/drop)
2. Drag and drop the entire `finvise-ai` folder
3. Your site goes live instantly with a free HTTPS link

### Connect GitHub for Auto-Deploy

1. Go to [app.netlify.com](https://app.netlify.com) and open your site
2. Go to **Site Configuration** → **Build and Deploy** → **Link site to Git**
3. Choose GitHub and select your repository
4. Set publish directory to `/` (root)
5. Click Deploy — now every GitHub push auto-updates your live site

---

## Financial and Legal Disclaimer

> **IMPORTANT:** FinVise AI provides automated financial summaries and AI-generated educational budgeting recommendations based solely on user-entered data. It is **not** a bank, registered financial planner, tax consultant, or licensed investment advisor. All investment and financial decisions should be verified with qualified professionals. Past market returns (like Nifty 50 historical averages) do not guarantee future performance.

---

## License

This project is licensed under the **MIT License** — free to use, modify, and distribute with attribution.

---

## Author

**Tarun Chavan**
- GitHub: [@tarunchavan2501-source](https://github.com/tarunchavan2501-source)
- Project: [FinVise AI — Personal Finance Advisor for India](https://chipper-toffee-138b1c.netlify.app)
