# FinVise AI — System Architecture

## Overview

FinVise AI is a **fully client-side single-page application (SPA)**. All logic, calculations, and UI rendering happen directly inside the user's browser. There is no mandatory backend server.

---

## Architecture Diagram

```
+----------------------------------------------------------+
|                     USER'S BROWSER                       |
|                                                          |
|   +------------------+     +------------------------+   |
|   |   index.html     |     |   Browser LocalStorage |   |
|   |  (All-in-One)    |<--->|   (Snapshots, API key) |   |
|   +------------------+     +------------------------+   |
|          |                                               |
|          |  Inlined CSS (style.css)                      |
|          |  Inlined JavaScript (app.js)                  |
|          |                                               |
|   +------v-----------+                                   |
|   |   JavaScript     |                                   |
|   |   Engine         |                                   |
|   |  - Budget calc   |                                   |
|   |  - SIP simulator |                                   |
|   |  - Health score  |                                   |
|   |  - Profile load  |                                   |
|   +------+-----------+                                   |
|          |                                               |
|   +------v-----------+     +------------------------+   |
|   |   Chart.js CDN   |     |  Google Gemini API     |   |
|   |   (Pie charts)   |     |  (AI advice - optional)|   |
|   +------------------+     +------------------------+   |
+----------------------------------------------------------+

Optional Local Backend (not needed for Netlify deployment):
+----------------------------------------------------------+
|   Python Flask Server (server.py)                        |
|   SQLite Database (finvise.db)                           |
|   Port: 5000                                             |
+----------------------------------------------------------+
```

---

## Component Breakdown

### 1. Frontend Layer (index.html)

The entire application is contained in a single `index.html` file with CSS and JavaScript inlined. This design choice ensures:

- **Zero dependency failures** — no external CSS/JS files that could fail to load
- **Instant Netlify deployment** — just drop one file
- **Offline capability** — works without internet (except Chart.js CDN and Gemini AI)

**Key HTML Sections:**

| Section ID | Purpose |
|:---|:---|
| `#hero` | Landing section with tagline and 3 feature pills |
| `#profiles` | 4 life situation profile cards (1-click load) |
| `#calculator` | Monthly income and expense entry form |
| `#budget-plan` | AI-generated 4-part budget plan display |
| `#simulator` | SIP and emergency fund calculator |
| `#how-it-works` | Step-by-step guide |
| `#history` | Saved monthly snapshots |
| `#gemini-config` | API key input for Gemini AI |

---

### 2. JavaScript Engine (app.js logic, inlined)

**Budget Calculation Engine:**
```
Input: Monthly Salary + Expense Fields
  |
  v
Calculate:
  - Total Expenses = sum of all expense fields
  - Remaining = Salary - Total Expenses
  - Needs % = (Rent + Groceries + Transport + Mobile) / Salary x 100
  - Wants % = (Dining + Entertainment + Shopping) / Salary x 100
  - Savings % = (SIP + Emergency Fund) / Salary x 100
  |
  v
Output:
  - Financial Health Score (0-100)
  - 50-30-20 Rule Compliance Status
  - Pie Chart (Chart.js)
  - Budget Plan Table
```

**SIP Wealth Simulator:**
```
Input: Monthly SIP Amount + Annual Return Rate (12% default)
  |
  v
Formula: FV = P x [((1 + r)^n - 1) / r] x (1 + r)
  Where:
    P = Monthly SIP amount
    r = Monthly rate = Annual rate / 12
    n = Number of months
  |
  v
Output: Projected wealth at 1, 3, 5, and 10 years
```

**Health Score Formula:**
```
Score = 100 points
  - If Needs > 50%: subtract 30 points
  - If Wants > 30%: subtract 25 points
  - If Savings < 20%: subtract 25 points
  - If Emergency Fund < 3 months expenses: subtract 20 points
Final Score: 0-100 (displayed with color: Green/Yellow/Red)
```

---

### 3. Data Storage (Browser LocalStorage)

No external database is required for core functionality. All user data lives locally:

| Key | Value Stored |
|:---|:---|
| `finvise_snapshots` | JSON array of monthly financial snapshots |
| `gemini_api_key` | User's Gemini API key (encrypted in browser) |

**Privacy Guarantee:** Data never leaves the user's device unless they explicitly use the Gemini AI feature.

---

### 4. Google Gemini AI Integration (Optional)

When the user provides their Gemini API key:

```
User Data (numbers) + Prompt Template
  |
  v
POST https://generativelanguage.googleapis.com/v1beta/models/gemini-1.5-flash:generateContent
  |
  v
AI-Generated Response (Markdown text)
  |
  v
Rendered in #budget-plan section (4 tabs)
```

The AI call goes directly from the user's browser to Google's API — it does not pass through any FinVise servers.

---

### 5. Optional Flask Backend (server.py)

For users who want persistent server-side storage:

```
Browser <---> Flask (server.py on port 5000) <---> SQLite (finvise.db)
```

This is **not required** for the Netlify deployment. It is provided for developers who want to extend the app with multi-user support or server-side analytics.

---

## Security Design

| Concern | Approach |
|:---|:---|
| No authentication needed | Single-user, local-only by design |
| API key security | Stored in browser LocalStorage only; never sent to our servers |
| No PII collection | No name, email, phone, or bank data ever requested |
| No tracking | No analytics, cookies, or fingerprinting |
| HTTPS | Enforced by Netlify CDN on all requests |

---

## Deployment Architecture

```
Developer's Machine
  |-- git push --> GitHub (tarunchavan2501-source/Personal-Finance-Advisor-Bot)
                        |
                        v (manual drag-and-drop or GitHub integration)
                   Netlify CDN
                        |
                        v
              https://chipper-toffee-138b1c.netlify.app
                   (Served globally from edge nodes)
```
