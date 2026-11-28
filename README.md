# Personal-Finance-Advisor-Bot

> **Live Website**: [(https://quiet-stardust-eacb3c.netlify.app)  
> **Platform**: Web (Mobile Phones, Tablets & Laptops)  
> **Target Audience**: Salaried Professionals, College Students, Freelancers, and Household Managers in India
# Personal-Finance-Advisor-Bot
(Documentation)

An intelligent personal finance and BFSI web application built with Python (Flask) and JavaScript. It evaluates loan eligibility, analyzes credit score health, computes EMI obligations, and delivers automated financial advisory recommendations.

---

## Table of Contents
1. [Overview](#overview)
2. [Core Features](#core-features)
3. [System Architecture](#system-architecture)
4. [Project Structure](#project-structure)
5. [Financial Logic and Formulas](#financial-logic-and-formulas)
6. [API Documentation](#api-documentation)
7. [Environment Variables](#environment-variables)
8. [Installation and Local Setup](#installation-and-local-setup)
9. [Deployment Guide](#deployment-guide)
10. [Troubleshooting and FAQ](#troubleshooting-and-faq)
11. [Disclaimer & License](#disclaimer--license)

---

## Overview

Personal-Finance-Advisor-Bot simplifies retail financial assessment by providing automated pre-qualification screening and financial advisory. Instead of requiring manual review, the application validates applicant profiles against standard debt-to-income (DTI) thresholds, credit brackets, and repayment models to estimate loan approvals, affordability, and risk ratings.

The project runs as a lightweight, production-ready Flask server with a responsive user interface and modular integrations for Claude AI advisory insights and Google Sheets audit logging.

---

## Core Features

- **Loan Qualification Engine:** Instant eligibility assessment based on monthly net income, existing liabilities, requested amounts, and credit profile.
- **Credit Health & Risk Analysis:** Evaluates applicant risk tiers (Low, Moderate, High) using standard lending benchmarks.
- **EMI & Amortization Calculator:** Calculates monthly installments, total interest charges, and loan tenure impacts.
- **Financial Advisory Engine:** Delivers structured, actionable tips to assist applicants in improving their financial standing.
- **Optional Claude AI Advisor:** Integrates with Anthropic's Claude API to generate contextual financial recommendations.
- **Optional Google Sheets Record Keeping:** Automatically logs user submissions to an external Google Sheet for tracking.
- **Production Health Monitoring:** Dedicated `/health` endpoint for uptime verification and deployment monitoring.

---

## System Architecture

```text
[ Client Browser ]
        │
        │ HTTP (Form Data / JSON)
        ▼
[ Flask Server (app.py) ]
        │
        ├── Input Validation & Sanitization
        ├── Financial Computation Engine (EMI, DTI, Risk)
        ├── Dynamic Templates (Jinja2 / index.html)
        │
        ├── [Optional] Anthropic Claude API (Advisory Insights)
        └── [Optional] Google Sheets API (Audit Log)
```

---

## Project Structure

```text
Personal-Finance-Advisor-Bot/
├── static/
│   ├── css/
│   │   └── style.css            # Custom UI styling and responsive layouts
│   └── js/
│       └── app.js               # Client-side validation & UI handlers
├── templates/
│   └── index.html               # Main dashboard UI
├── .env.example                 # Template for environment configuration
├── app.py                       # Core Flask application and endpoints
├── Procfile                     # Web process config for cloud deployments (Gunicorn)
├── render.yaml                  # Infrastructure-as-code for Render deployment
├── requirements.txt             # Project Python dependencies
├── LICENSE                      # MIT Open-Source License
└── README.md                    # Project documentation
```

---

## Financial Logic and Formulas

### 1. Debt-to-Income (DTI) Ratio
Lenders measure borrower repayment capability using the Debt-to-Income ratio:

$$\text{DTI (\%)} = \left( \frac{\text{Existing Monthly Debt} + \text{Proposed Loan EMI}}{\text{Net Monthly Income}} \right) \times 100$$

- **DTI <= 40%:** Low Risk (Eligible / Standard Approval)
- **40% < DTI <= 50%:** Moderate Risk (Conditional Approval / Lower Principal)
- **DTI > 50%:** High Risk (Ineligible / High Debt Burden)

### 2. Standard EMI Calculation Formula
$$\text{EMI} = P \times r \times \frac{(1 + r)^n}{(1 + r)^n - 1}$$

Where:
- $P$ = Principal Loan Amount
- $r$ = Monthly interest rate ($\text{Annual Rate} \div 12 \div 100$)
- $n$ = Loan tenure in months

---

## API Documentation

### 1. Health Check
- **Endpoint:** `GET /health`
- **Purpose:** Verifies web service availability.
- **Response (200 OK):**
  ```json
  {
    "status": "healthy"
  }
  ```

### 2. Loan Evaluation Request
- **Endpoint:** `POST /evaluate` (or corresponding action route in `app.py`)
- **Headers:** `Content-Type: application/json`
- **Request Body:**
  ```json
  {
    "monthly_income": 60000,
    "existing_emi": 5000,
    "requested_amount": 300000,
    "tenure_months": 24,
    "credit_score": 750
  }
  ```
- **Response Body (200 OK):**
  ```json
  {
    "status": "success",
    "eligible": true,
    "calculated_emi": 13915.42,
    "dti_ratio": 31.52,
    "risk_level": "Low",
    "message": "Applicant meets low-risk criteria for approval."
  }
  ```

---

## Environment Variables

Personal-Finance-Advisor-Bot works out of the box in standalone rule-based mode. To enable external cloud services, configure `.env` based on `.env.example`:

| Key | Required | Default | Description |
| :--- | :---: | :---: | :--- |
| `PORT` | No | `5000` | Local web server port |
| `FLASK_ENV` | No | `production` | Environment mode (`development` or `production`) |
| `ANTHROPIC_API_KEY` | Optional | `None` | Anthropic API key for Claude advisory suggestions |
| `GOOGLE_SHEETS_CREDENTIALS` | Optional | `None` | Service account JSON path/string for record keeping |
| `SPREADSHEET_ID` | Optional | `None` | Google Sheet ID for storing applications |

---

## Installation and Local Setup

### System Prerequisites
- Python 3.9+
- Git

### 1. Clone the Repository
```bash
git clone https://github.com/your-username/Personal-Finance-Advisor-Bot.git
cd Personal-Finance-Advisor-Bot
```

### 2. Set Up Virtual Environment
- **Windows:**
  ```powershell
  python -m venv .venv
  .\.venv\Scripts\activate
  ```
- **macOS / Linux:**
  ```bash
  python3 -m venv .venv
  source .venv/bin/activate
  ```

### 3. Install Dependencies
```bash
pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Configure Environment (Optional)
```bash
cp .env.example .env
```

### 5. Launch Application
```bash
python app.py
```
Open your browser and navigate to: `http://127.0.0.1:5000`

---

## Deployment Guide

### Deploying to Render
This repository includes a `render.yaml` blueprint for automated deployment:
1. Go to [Render Dashboard](https://dashboard.render.com).
2. Select **New +** ➔ **Blueprint**.
3. Connect your `Personal-Finance-Advisor-Bot` repository.
4. Render automatically configures:
   - **Environment:** Python
   - **Build Command:** `pip install -r requirements.txt`
   - **Start Command:** `gunicorn app:app` (via `Procfile`)
5. Click **Apply** to deploy.

---

## Troubleshooting and FAQ

- **Port Conflict:** If port 5000 is occupied, set an alternative port:
  - Windows: `$env:PORT="5050"; python app.py`
  - macOS/Linux: `PORT=5050 python app.py`
- **ModuleNotFoundError:** Ensure your virtual environment is active before running `pip install -r requirements.txt`.
- **External Keys Not Provided:** If API keys are omitted, the application runs locally using rule-based calculations without errors.

---

## Disclaimer & License

- **Disclaimer:** This project is developed for educational and portfolio demonstration purposes. It does not provide certified financial advice or official banking underwriting.
- **License:** Distributed under the [MIT License](LICENSE).
   git clone [https://github.com/tarunchavan2501-source/Personal-Finance-Advisor-Bot
