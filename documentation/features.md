# FinVise AI — Feature Specifications

## Feature 1: Life Situation Profiles (1-Click Load)

**Description:**  
Four pre-built profile cards representing common Indian financial situations. Clicking any profile instantly fills all expense fields with realistic example data and runs the budget calculation automatically.

**Profiles:**

| Profile | Salary | Key Characteristics |
|:---|:---|:---|
| Salaried Professional | Rs. 85,000/month | Fixed EMI, mutual fund investment, stable income |
| College Student | Rs. 15,000/month | Tight budget, mess food, micro SIP of Rs. 500 |
| Freelancer | Rs. 60,000/month | Variable income, 6-month runway, advance tax reserve |
| Household Manager | Rs. 1,20,000/month | Family budget, school fees, medical coverage |

**Technical Implementation:**
- JavaScript `loadProfile(profileName)` function
- Pre-defined JSON data objects for each profile
- Auto-triggers `calculateBudget()` after field population

---

## Feature 2: Monthly Budget Calculator

**Description:**  
A clean form where users enter their actual monthly income and expenses across Indian-relevant categories.

**Input Fields:**

| Field | Description | Example Value |
|:---|:---|:---|
| Monthly Salary (In Hand) | Take-home pay after taxes | Rs. 50,000 |
| Rent / Home Loan EMI | Housing cost | Rs. 15,000 |
| Groceries and Food | Kirana, BigBasket, Zepto | Rs. 6,000 |
| Transport | Bus, Metro, Petrol, Cab | Rs. 3,000 |
| Mobile and Internet | Phone + broadband bills | Rs. 1,200 |
| Dining Out | Zomato, Swiggy, restaurants | Rs. 3,000 |
| Entertainment | OTT, movies, outings | Rs. 1,500 |
| Other EMIs | Vehicle loan, personal loan | Rs. 5,000 |
| Education | School fees, online courses | Rs. 2,000 |
| Medical and Insurance | Health insurance, medicines | Rs. 1,500 |
| Monthly SIP | Mutual fund investment | Rs. 5,000 |
| Emergency Fund | Safety buffer contribution | Rs. 3,000 |

---

## Feature 3: 50-30-20 Financial Health Engine

**Description:**  
Evaluates the user's budget against the globally accepted 50-30-20 rule and calculates a Health Score.

**Rule Breakdown:**

| Category | Target | Included Expenses |
|:---|:---|:---|
| Needs | 50% or less | Rent, Groceries, Transport, Mobile, Medical |
| Wants | 30% or less | Dining, Entertainment, Shopping |
| Savings | 20% or more | SIP, Emergency Fund |

**Health Score Calculation:**

| Condition | Points Deducted |
|:---|:---|
| Needs above 50% | -30 points |
| Wants above 30% | -25 points |
| Savings below 20% | -25 points |
| Emergency fund less than 3 months expenses | -20 points |

**Score Interpretation:**

| Score | Status | Color |
|:---|:---|:---|
| 80-100 | Excellent financial health | Green |
| 60-79 | Good, some improvements needed | Yellow |
| 40-59 | Fair, significant changes recommended | Orange |
| 0-39 | Critical, immediate action needed | Red |

**Output:**
- Numerical health score (e.g., "72/100")
- Status label
- Pie chart showing Needs/Wants/Savings split
- Comparison table (Recommended vs Actual)

---

## Feature 4: AI Budget Plan (4-Tab Report)

**Description:**  
When Google Gemini API is configured, generates a full personalized financial report in 4 sections.

**Report Sections:**

**Tab 1 — Customized Budget Plan**
- Month-by-month income and expense breakdown
- Recommended amounts for each category
- Gap analysis (over/under spending by category)

**Tab 2 — Saving Suggestions and Optimization**
- Specific actionable tips based on the user's actual numbers
- Quick wins (e.g., "Reduce Swiggy orders from 3x/week to 1x/week = Rs. 1,500 saved")
- Medium-term goal recommendations

**Tab 3 — India-Specific Wealth and Tax Strategy**
- Section 80C investments (ELSS, PPF, NPS) guidance
- Term insurance recommendations based on income
- Health insurance coverage advice
- SIP fund category suggestions (Large Cap, Flexi Cap, etc.)

**Tab 4 — Monthly Financial Executive Summary**
- One-page overview of complete financial picture
- Net worth tracking suggestion
- 3-month and 6-month action plan

---

## Feature 5: SIP Wealth Simulator

**Description:**  
Interactive calculator showing how small monthly investments grow into large wealth over time using compound interest.

**Inputs:**
- Monthly SIP Amount (slider + text input)
- Expected Annual Return (default: 12%, editable)

**Outputs:**

| Time Period | Example Output (Rs. 5,000/month at 12%) |
|:---|:---|
| 1 Year | Rs. 63,412 |
| 3 Years | Rs. 2,15,453 |
| 5 Years | Rs. 4,08,348 |
| 10 Years | Rs. 11,50,193 |

**Emergency Runway Calculator:**
- Shows how many months the user can survive without income
- Based on: Emergency Fund Total / Monthly Expenses
- Target: 6 months minimum

---

## Feature 6: Monthly Snapshot History

**Description:**  
Lets users save their financial data at the end of each month and compare trends over time.

**Saved Data Per Snapshot:**
- Month and Year label
- All 12 expense field values
- Health Score
- 50-30-20 percentages
- Remaining balance

**History Table Columns:**
- Month | Salary | Total Expenses | Remaining | Health Score | Action (Reload / Delete)

---

## Feature 7: Google Gemini AI Configuration

**Description:**  
One-time setup section where users paste their free Google Gemini API key to unlock AI-generated advice.

**Setup Steps Shown to User:**
1. Go to aistudio.google.com (free)
2. Click "Get API Key"
3. Paste the key in the input box
4. Click Save

**Security Note Shown:**
> "Your API key is saved only in your browser. It is never sent to our servers."

---

## Feature 8: Responsive Design (Mobile + Laptop)

**Description:**  
The entire platform adapts to any screen size with no horizontal scrolling.

**Breakpoints:**

| Device | Screen Width | Layout |
|:---|:---|:---|
| Mobile | Below 480px | Single column, stacked sections |
| Tablet | 480px to 768px | 2-column grid for some sections |
| Laptop | Above 768px | Full multi-column layout |

**Mobile Optimizations:**
- Touch-friendly buttons (minimum 44px tap targets)
- Readable font sizes (minimum 16px)
- No horizontal overflow
- Collapsible sections on small screens

---

## Planned Future Features (Roadmap)

| Feature | Priority | Status |
|:---|:---|:---|
| Multi-month trend chart | High | Planned |
| PDF export of budget plan | High | Planned |
| Goal tracking (Car, Home, Vacation) | Medium | Planned |
| Family budget split view | Medium | Planned |
| Tax calculator (old vs new regime) | High | Planned |
| Multi-language support (Hindi, Marathi) | Low | Planned |
| PWA (Install as mobile app) | Medium | Planned |
| Shared budget with partner/spouse | Low | Planned |
