# FinVise AI — User Workflow and Data Flow

## Complete User Journey

```
START
  |
  v
User opens FinVise AI website
  |
  v
[Landing Page - Hero Section]
  - Reads tagline: "Take charge of every rupee, with an AI advisor in your pocket"
  - Sees 3 feature pills: Private by design | Built for India | Instant AI plans
  |
  v
[Choose Life Situation - Optional Step]
  - User clicks one of 4 profile cards:
    -> Salaried Professional (Rs. 85,000)
    -> College Student (Rs. 15,000)
    -> Freelancer (Rs. 60,000)
    -> Household Manager (Rs. 1,20,000)
  - All expense fields auto-fill with realistic Indian example data
  |
  v
[Enter Monthly Numbers - Calculator Section]
  - Monthly Salary (In Hand)
  - Rent / Home Loan EMI
  - Groceries and Food
  - Transport (Bus/Auto/Petrol/Cab)
  - Mobile and Internet Bill
  - Dining Out and Entertainment
  - Shopping (Clothes, Online Orders)
  - Other EMIs (Vehicle, Personal Loan)
  - Education (School/College/Courses)
  - Medical and Insurance
  - Monthly Savings / SIP Amount
  - Emergency Fund Contribution
  |
  v
[Click "Calculate My Budget Plan"]
  |
  v
[Results Page - Financial Health Dashboard]
  - Health Score (0 to 100)
  - 50-30-20 Rule breakdown (Needs / Wants / Savings %)
  - Pie Chart showing expense distribution
  - Budget plan table (Recommended vs Actual vs Difference)
  |
  v
[Optional: Get AI Budget Plan]
  - If Gemini API key is configured:
    -> Sends numbers to Google Gemini API
    -> Receives 4-part personalized advice:
       1. Customized Budget Plan
       2. Saving Suggestions
       3. India-Specific Wealth Strategy
       4. Monthly Financial Executive Summary
  - If no API key: Shows offline calculation summary only
  |
  v
[SIP Wealth Simulator]
  - User adjusts monthly SIP amount slider
  - Sees projected wealth at 1, 3, 5, and 10 years
  - Sees Emergency Fund runway calculation
  |
  v
[Save This Month's Snapshot - Optional]
  - Saves all numbers to browser local storage
  - Shows in "History" section for future reference
  |
  v
END (User can return anytime - data saved locally)
```

---

## Data Flow Diagram

```
User Input (Form Fields)
        |
        v
JavaScript Validation
  - Are all required fields filled?
  - Are values positive numbers?
        |
        v
Budget Engine Calculations
  - Total Expenses
  - Remaining Balance
  - Category Percentages (Needs/Wants/Savings)
  - Health Score
        |
        +-----> Chart.js (Renders Pie Chart)
        |
        +-----> DOM Update (Shows results in page)
        |
        +-----> LocalStorage (If user saves snapshot)
        |
        +-----> [IF API Key set] Google Gemini API
                      |
                      v
                 AI Response (Markdown)
                      |
                      v
                 Rendered in Budget Plan Tabs
```

---

## Life Situation Profile Auto-Fill Flow

```
User clicks "Load Salaried Profile"
  |
  v
JavaScript profileData object:
  {
    salary: 85000,
    rent: 22000,
    groceries: 8000,
    transport: 4000,
    mobile: 1000,
    dining: 5000,
    entertainment: 3000,
    emi: 12000,
    education: 2000,
    medical: 2000,
    savings: 10000,
    emergency: 5000
  }
  |
  v
All form fields populated instantly
  |
  v
"Calculate My Budget Plan" auto-triggered
  |
  v
User sees full financial health analysis for that profile
```

---

## SIP Simulator Calculation Flow

```
User Input:
  - Monthly SIP: Rs. X
  - Expected Return: 12% per annum (default, Nifty 50 historical)
  |
  v
For each time period (1 year, 3 years, 5 years, 10 years):
  |
  Monthly Rate (r) = 12% / 12 = 1% = 0.01
  Months (n) = Years x 12
  |
  Future Value = X x [((1 + r)^n - 1) / r] x (1 + r)
  |
  v
Display:
  "In 10 years, your Rs. X/month SIP could grow to Rs. Y"
```

---

## Snapshot Save and Load Flow

```
User clicks "Save This Month"
  |
  v
JavaScript collects:
  - Current date and month label
  - All form values
  - Calculated health score
  - Budget percentages
  |
  v
Stored as JSON in localStorage["finvise_snapshots"]
  |
  v
History Section updates to show new entry

---

User returns next time and opens History:
  |
  v
JavaScript reads localStorage["finvise_snapshots"]
  |
  v
Renders table showing all past months with scores
  |
  v
User can click any month to reload those numbers
```

---

## Gemini AI Integration Flow

```
User enters API Key in "Gemini AI Configuration" section
  |
  v
Key saved to localStorage["gemini_api_key"]
  |
  v
User clicks "Get My AI Budget Plan"
  |
  v
JavaScript builds prompt:
  "You are a personal finance advisor for India.
   User's monthly salary: Rs. X
   Expenses: [all categories with values]
   Health Score: Y/100
   Please provide: [4-part advice in simple English]"
  |
  v
POST to: https://generativelanguage.googleapis.com/v1beta/models/gemini-1.5-flash:generateContent
  Headers: { "Content-Type": "application/json" }
  Body: { contents: [{ parts: [{ text: prompt }] }] }
  |
  v
Response: { candidates: [{ content: { parts: [{ text: "AI advice..." }] } }] }
  |
  v
Advice displayed in 4 tabs:
  - Tab 1: Customized Budget Plan
  - Tab 2: Saving Suggestions
  - Tab 3: India Wealth Strategy
  - Tab 4: Executive Summary
```
