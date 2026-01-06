# Wealth Companion - Product Specification v1.0

## 1. Problem Statement

High Net Worth Individuals (HNW) in the US manage assets across multiple classes and institutions (stocks, mutual funds, AIFs, real estate, private equity, art, offshore accounts) but lack:
- A single unified view of their total net worth
- Clear visibility into asset allocation and exposure across geographies
- Ability to answer liquidity questions (e.g., "How much cash can I access in 90 days?")
- Tools to simulate financial scenarios (e.g., "What if markets drop 20%?")
- A trustworthy alternative to advisor-driven insights where incentive alignment is unclear

**Target User:** US-based HNW individual currently working with private banks, wealth managers, or family offices. Price insensitive but highly sensitive to privacy, security, and trust.

---

## 2. In-Scope / Out-of-Scope

### In-Scope (v1)
- Dashboard displaying total net worth aggregated from multiple sources
- Asset allocation visualization by class (equity, debt, real estate, alternatives)
- Scenario simulation engine (market crash, interest rate changes)
- AI-powered natural language Q&A for portfolio analysis (non-advisory)
- Integration with major US brokerages (Schwab, Fidelity, Merrill Lynch)
- Integration with US bank accounts (checking, savings, money market)
- Manual entry interface for illiquid assets (real estate, PE, VC, private businesses)
- User authentication and session management
- Data refresh mechanism (frequency TBD in Open Questions)

### Out-of-Scope (v1)
- Investment advice or recommendations (regulatory constraint)
- Trade execution or brokerage functionality
- Mass market features or onboarding flows
- Offshore account integrations
- Advisor collaboration features (comments, sharing)
- Mobile applications (web-only v1)
- Tax optimization or reporting features
- Estate planning tools
- Advisor or family office admin portals

---

## 3. Assumptions

### Product Assumptions
1. Users will tolerate manual entry for illiquid assets in v1
2. Users check their portfolio on a weekly basis (not daily)
3. Premium UX with minimal, clean design will resonate with HNW users
4. "Source of truth" means accuracy is prioritized over real-time updates
5. Users will connect 3-10 accounts on average

### User Behavior Assumptions
1. Users are already digitally savvy enough to use brokerage websites
2. Users will complete onboarding even if it takes 15-30 minutes (account linking)
3. Users trust third-party aggregators if security credentials are displayed
4. Users expect explainability for AI-generated insights

### Data Assumptions
1. Brokerage APIs (Plaid, Yodlee, or direct integrations) can provide holdings, valuations, and cost basis
2. Real-time market data for public securities is accessible via vendor (e.g., Bloomberg, Refinitiv)
3. Manual entry data accuracy is the user's responsibility
4. Historical data for scenario simulation is available for lookback period of at least 10 years

### Technical Assumptions
1. Third-party data aggregation services (Plaid/Yodlee) can handle brokerage connections
2. AI model (e.g., GPT-4, Claude) can be fine-tuned or prompted to answer portfolio questions without giving advice
3. System can scale to 10,000 users in v1
4. Cloud infrastructure (AWS/GCP/Azure) will be used
5. Compliance with SOC 2 Type II is achievable within 12 months

### Regulatory Assumptions
1. Product does not require registration as an investment advisor if no advice is given
2. Displaying aggregated portfolio data does not violate SEC/FINRA rules
3. AI-generated insights qualify as "educational" not "advisory" if properly disclaimed
4. ASSUMPTION: Legal counsel will validate these assumptions before launch

---

## 4. Functional Requirements

### FR-1: User Authentication & Authorization
1. System MUST support secure user registration with email + password
2. System MUST enforce multi-factor authentication (MFA) via TOTP or SMS
3. System MUST support session management with 30-minute idle timeout
4. System MUST support password reset via email verification
5. System MUST log all authentication events for audit trail

### FR-2: Account Linking
6. System MUST allow users to link brokerage accounts via OAuth or credential-based auth
7. System MUST support linking to: Schwab, Fidelity, Merrill Lynch (minimum v1 set)
8. System MUST allow users to link bank accounts (checking, savings, money market)
9. System MUST display connection status (connected, failed, needs re-auth)
10. System MUST allow users to re-authenticate accounts without deleting historical data
11. System MUST allow users to unlink accounts

### FR-3: Manual Asset Entry
12. System MUST allow users to manually add illiquid assets with fields:
    - Asset name (text)
    - Asset type (dropdown: Real Estate, Private Equity, Venture Capital, Art, Private Business, Other)
    - Estimated value (currency)
    - Last valuation date (date picker)
    - Optional notes (text area)
13. System MUST allow users to edit or delete manually entered assets
14. System MUST display manual assets separately in UI with visual indicator (e.g., "Manually Entered")

### FR-4: Net Worth Dashboard
15. System MUST display total net worth as a single numeric value with currency
16. System MUST show net worth change over time: 1 day, 1 week, 1 month, 1 year, YTD, All Time
17. System MUST display net worth trend as a line chart with configurable time ranges
18. System MUST calculate net worth as sum of: liquid assets + manual assets (liabilities excluded from v1)
19. System MUST refresh linked account data on user-initiated refresh or scheduled sync (frequency TBD)

### FR-5: Asset Allocation View
20. System MUST categorize assets into: Equity, Fixed Income (Debt), Real Estate, Alternatives, Cash & Equivalents
21. System MUST display asset allocation as:
    - Pie chart showing percentage breakdown
    - Table showing class, value, percentage, and change
22. System MUST allow drill-down into each asset class to see individual holdings
23. System MUST show geographic exposure: US vs International (based on asset domicile or underlying exposure if available)

### FR-6: Scenario Simulation
24. System MUST allow users to run "What-If" scenarios with parameters:
    - Market drop: -5%, -10%, -20%, -30%, -50% (dropdown)
    - Interest rate change: +1%, +2%, +3% or -1%, -2% (dropdown)
    - Custom: User-defined % change to specific asset class
25. System MUST display scenario results showing:
    - Projected net worth
    - Change from current net worth ($ and %)
    - Asset class breakdown after scenario
26. System MUST persist scenario history (last 10 simulations per user)
27. System MUST apply scenarios only to liquid, marketable assets (not manual entries unless user-specified)

### FR-7: Liquidity Analysis
28. System MUST calculate and display "Available Liquidity" in time horizons:
    - Immediate (T+0): Cash and money market
    - 30 days: Cash + publicly traded securities
    - 90 days: Cash + securities + bonds
29. System MUST display liquidity as both $ amount and % of net worth
30. System MUST mark illiquid assets (PE, VC, Real Estate, Art) as excluded from liquidity calculations

### FR-8: AI-Powered Q&A
31. System MUST provide a text input interface for users to ask natural language questions
32. System MUST support questions in scope:
    - "What is my exposure to US equities?"
    - "How liquid am I if I need cash in 90 days?"
    - "What happens if the market drops 20%?"
    - "What percentage of my portfolio is in tech stocks?"
33. System MUST NOT provide investment advice, buy/sell recommendations, or predictions
34. System MUST display a disclaimer: "This is educational information, not investment advice."
35. System MUST show explainability: cite data sources or calculations used to answer
36. System MUST log all user questions and AI responses for audit and compliance review

### FR-9: Data Refresh & Sync
37. System MUST allow users to manually trigger data refresh for linked accounts
38. System MUST display last sync timestamp for each account
39. System MUST handle partial failures (e.g., 1 of 5 accounts fails to sync) gracefully
40. System MUST notify users if sync fails with actionable error message (e.g., "Re-authenticate Schwab account")

---

## 5. Non-Functional Requirements

### NFR-1: Security
- System MUST encrypt data at rest using AES-256
- System MUST encrypt data in transit using TLS 1.3
- System MUST NOT store user brokerage credentials directly (use OAuth or token-based auth)
- System MUST implement role-based access control (RBAC)
- System MUST pass penetration testing before production launch
- System MUST comply with SOC 2 Type II requirements (audit within 12 months)

### NFR-2: Privacy
- System MUST allow users to delete all data on account closure
- System MUST NOT share user data with third parties except as required for core functionality (e.g., Plaid)
- System MUST display a clear privacy policy on signup
- System MUST log all data access for audit trail (who accessed what, when)

### NFR-3: Performance
- Dashboard load time MUST be < 3 seconds for users with up to 10 linked accounts
- Data refresh (sync) MUST complete within 60 seconds for up to 10 accounts
- Scenario simulation MUST return results within 2 seconds
- AI Q&A response time MUST be < 5 seconds

### NFR-4: Scalability
- System MUST support up to 10,000 concurrent users in v1
- System MUST support up to 100,000 portfolio holdings across all users

### NFR-5: Availability
- System MUST maintain 99.5% uptime (excluding planned maintenance)
- Planned maintenance windows MUST be communicated 48 hours in advance

### NFR-6: Usability
- UI MUST feel "premium" and "minimal" (specific design system TBD)
- System MUST NOT resemble retail investment apps (Robinhood, E*TRADE)
- UI MUST be accessible on desktop browsers: Chrome, Safari, Firefox, Edge (latest 2 versions)
- Mobile responsiveness is NOT required for v1

### NFR-7: Compliance
- System MUST log all AI-generated responses for regulatory review
- System MUST include disclaimers that product does not provide investment advice
- System MUST undergo legal review before launch to ensure SEC/FINRA compliance

### NFR-8: Accuracy
- Net worth calculation accuracy MUST be within 0.1% of true value (accounting for stale manual data)
- Asset valuations MUST use end-of-day pricing or latest available market data

---

## 6. System Overview

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                         Frontend (Web)                       │
│  - React/Vue/Angular (TBD)                                  │
│  - Dashboard, Asset Allocation, Scenario Sim, AI Chat UI    │
└────────────────────┬────────────────────────────────────────┘
                     │ HTTPS / REST or GraphQL
┌────────────────────▼────────────────────────────────────────┐
│                    API Gateway / Backend                     │
│  - Authentication & Authorization (JWT)                     │
│  - User Management                                          │
│  - Portfolio Aggregation Service                            │
│  - Scenario Simulation Engine                               │
│  - AI Q&A Service (LLM Integration)                         │
└────┬──────────┬───────────┬────────────┬────────────────────┘
     │          │           │            │
     ▼          ▼           ▼            ▼
┌─────────┐ ┌───────┐ ┌─────────┐ ┌──────────────┐
│ User DB │ │Plaid/ │ │ Market  │ │  LLM API     │
│(Postgres│ │Yodlee │ │ Data    │ │ (OpenAI/     │
│   /     │ │  API  │ │ Provider│ │  Anthropic)  │
│ MySQL)  │ │       │ │ (API)   │ │              │
└─────────┘ └───────┘ └─────────┘ └──────────────┘
```

### Data Flow
1. User links brokerage account → Backend calls Plaid/Yodlee → Fetch holdings
2. Backend fetches market prices → Calculates net worth → Stores in DB
3. Frontend requests dashboard → Backend returns aggregated data
4. User asks AI question → Backend sends context to LLM → Returns answer with disclaimer

---

## 7. API Contracts

_Note: These are placeholder contracts. Actual implementation may use REST or GraphQL._

### 7.1 Authentication

#### POST `/api/auth/register`
**Request:**
```json
{
  "email": "user@example.com",
  "password": "SecurePassword123!",
  "full_name": "John Doe"
}
```
**Response (201):**
```json
{
  "user_id": "uuid",
  "email": "user@example.com",
  "mfa_required": true
}
```
**Errors:**
- 400: Invalid email or password format
- 409: Email already exists

#### POST `/api/auth/login`
**Request:**
```json
{
  "email": "user@example.com",
  "password": "SecurePassword123!",
  "mfa_code": "123456"
}
```
**Response (200):**
```json
{
  "access_token": "jwt_token",
  "refresh_token": "jwt_refresh",
  "expires_in": 3600
}
```
**Errors:**
- 401: Invalid credentials
- 403: MFA code incorrect

---

### 7.2 Account Linking

#### POST `/api/accounts/link`
**Request:**
```json
{
  "institution": "schwab",
  "auth_method": "oauth",
  "auth_token": "oauth_token_from_plaid"
}
```
**Response (201):**
```json
{
  "account_id": "uuid",
  "institution": "schwab",
  "status": "connected",
  "last_synced": "2026-01-06T10:00:00Z"
}
```
**Errors:**
- 400: Invalid institution or auth token
- 500: Failed to connect to institution

#### GET `/api/accounts`
**Response (200):**
```json
{
  "accounts": [
    {
      "account_id": "uuid",
      "institution": "schwab",
      "account_type": "brokerage",
      "status": "connected",
      "last_synced": "2026-01-06T10:00:00Z"
    }
  ]
}
```

#### DELETE `/api/accounts/{account_id}`
**Response (204):** No content
**Errors:**
- 404: Account not found

---

### 7.3 Manual Assets

#### POST `/api/assets/manual`
**Request:**
```json
{
  "name": "NYC Apartment",
  "type": "real_estate",
  "value": 2500000.00,
  "currency": "USD",
  "valuation_date": "2026-01-01",
  "notes": "Upper East Side, 2BR"
}
```
**Response (201):**
```json
{
  "asset_id": "uuid",
  "name": "NYC Apartment",
  "type": "real_estate",
  "value": 2500000.00,
  "currency": "USD",
  "valuation_date": "2026-01-01",
  "created_at": "2026-01-06T10:00:00Z"
}
```
**Errors:**
- 400: Invalid asset type or value

#### GET `/api/assets/manual`
**Response (200):**
```json
{
  "assets": [
    {
      "asset_id": "uuid",
      "name": "NYC Apartment",
      "type": "real_estate",
      "value": 2500000.00,
      "currency": "USD",
      "valuation_date": "2026-01-01"
    }
  ]
}
```

#### PUT `/api/assets/manual/{asset_id}`
**Request:** Same as POST
**Response (200):** Updated asset object

#### DELETE `/api/assets/manual/{asset_id}`
**Response (204):** No content

---

### 7.4 Dashboard & Net Worth

#### GET `/api/portfolio/networth`
**Query Params:**
- `time_range`: `1d`, `1w`, `1m`, `1y`, `ytd`, `all` (optional, default: `all`)

**Response (200):**
```json
{
  "total_net_worth": 10500000.00,
  "currency": "USD",
  "change": {
    "amount": 50000.00,
    "percentage": 0.48,
    "time_period": "1w"
  },
  "last_updated": "2026-01-06T10:00:00Z",
  "historical_data": [
    {"date": "2026-01-01", "value": 10400000.00},
    {"date": "2026-01-06", "value": 10500000.00}
  ]
}
```

---

### 7.5 Asset Allocation

#### GET `/api/portfolio/allocation`
**Response (200):**
```json
{
  "allocation": [
    {
      "asset_class": "equity",
      "value": 6000000.00,
      "percentage": 57.14,
      "change_1d": 0.5
    },
    {
      "asset_class": "fixed_income",
      "value": 2000000.00,
      "percentage": 19.05,
      "change_1d": 0.1
    },
    {
      "asset_class": "real_estate",
      "value": 2500000.00,
      "percentage": 23.81,
      "change_1d": 0.0
    }
  ],
  "geographic_exposure": {
    "us": 70.0,
    "international": 30.0
  }
}
```

---

### 7.6 Scenario Simulation

#### POST `/api/portfolio/simulate`
**Request:**
```json
{
  "scenario_type": "market_drop",
  "parameters": {
    "market_drop_percentage": -20
  }
}
```
**Response (200):**
```json
{
  "scenario_id": "uuid",
  "projected_net_worth": 8900000.00,
  "change": {
    "amount": -1600000.00,
    "percentage": -15.24
  },
  "allocation_after": [
    {"asset_class": "equity", "value": 4800000.00, "percentage": 53.93},
    {"asset_class": "fixed_income", "value": 1600000.00, "percentage": 17.98},
    {"asset_class": "real_estate", "value": 2500000.00, "percentage": 28.09}
  ]
}
```
**Errors:**
- 400: Invalid scenario parameters

#### GET `/api/portfolio/scenarios`
**Response (200):**
```json
{
  "scenarios": [
    {
      "scenario_id": "uuid",
      "created_at": "2026-01-06T10:00:00Z",
      "scenario_type": "market_drop",
      "parameters": {"market_drop_percentage": -20},
      "projected_net_worth": 8900000.00
    }
  ]
}
```

---

### 7.7 Liquidity Analysis

#### GET `/api/portfolio/liquidity`
**Response (200):**
```json
{
  "liquidity": {
    "immediate": {
      "amount": 500000.00,
      "percentage_of_networth": 4.76
    },
    "30_days": {
      "amount": 6500000.00,
      "percentage_of_networth": 61.90
    },
    "90_days": {
      "amount": 8000000.00,
      "percentage_of_networth": 76.19
    }
  }
}
```

---

### 7.8 AI Q&A

#### POST `/api/ai/ask`
**Request:**
```json
{
  "question": "What is my exposure to US equities?"
}
```
**Response (200):**
```json
{
  "answer": "You have $6,000,000 (57.14% of your portfolio) in equity, with approximately 70% ($4,200,000) in US-domiciled stocks.",
  "sources": [
    "Portfolio allocation data as of 2026-01-06",
    "Geographic exposure calculated from holdings"
  ],
  "disclaimer": "This is educational information, not investment advice."
}
```
**Errors:**
- 400: Question is unclear or out of scope
- 429: Rate limit exceeded

---

### 7.9 Data Refresh

#### POST `/api/accounts/{account_id}/sync`
**Response (202):**
```json
{
  "sync_job_id": "uuid",
  "status": "in_progress"
}
```

#### GET `/api/accounts/{account_id}/sync/{sync_job_id}`
**Response (200):**
```json
{
  "sync_job_id": "uuid",
  "status": "completed",
  "last_synced": "2026-01-06T10:05:00Z",
  "errors": []
}
```
**Possible statuses:** `in_progress`, `completed`, `failed`, `partial_success`

---

## 8. State Model

### User Account States
```
┌──────────────┐
│ Unregistered │
└──────┬───────┘
       │ register
       ▼
┌──────────────┐
│  Registered  │◄─────┐
└──────┬───────┘      │
       │ setup MFA    │ logout
       ▼              │
┌──────────────┐      │
│ MFA Enabled  ├──────┘
└──────┬───────┘
       │ login
       ▼
┌──────────────┐
│Authenticated │
└──────┬───────┘
       │ idle timeout / logout
       ▼
  (back to Registered)
```

### Linked Account States
```
┌─────────────┐
│   Pending   │ (user initiated linking)
└──────┬──────┘
       │
       ├─success──────► ┌───────────┐
       │                │ Connected │◄──┐
       │                └─────┬─────┘   │
       │                      │         │ re-auth
       │                      │ sync    │ success
       │                      ▼         │
       │                ┌─────────────┐ │
       │                │   Synced    ├─┘
       │                └─────┬───────┘
       │                      │ sync fails
       │                      ▼
       └─failure────────► ┌──────────────┐
                          │ Needs Reauth │
                          └──────────────┘
                                 │
                                 │ user unlinks
                                 ▼
                            ┌──────────┐
                            │ Unlinked │
                            └──────────┘
```

### Scenario Simulation States
```
┌─────────────┐
│   Created   │ (user defines scenario)
└──────┬──────┘
       │ calculate
       ▼
┌─────────────┐
│  Completed  │ (results ready)
└─────────────┘
```

---

## 9. Edge Cases & Failure Modes

### Edge Case: Account Sync Partial Failure
**Scenario:** User has 5 linked accounts; 4 sync successfully, 1 fails (e.g., Schwab timeout).
**Expected Behavior:**
- Display 4 synced accounts with updated data
- Mark Schwab as "Needs Reauth" or "Sync Failed"
- Show banner: "1 account failed to sync. Click to resolve."
- Net worth calculation uses last known data for failed account with timestamp indicator

### Edge Case: Stale Manual Asset Valuation
**Scenario:** User entered real estate value 2 years ago, never updated.
**Expected Behavior:**
- Display asset with "Last updated 2 years ago" warning
- Optionally, prompt user to re-value if older than 1 year (UI nudge, not blocking)

### Edge Case: Zero Net Worth or Negative (Liabilities)
**Scenario:** User has no assets or liabilities exceed assets.
**Expected Behavior:**
- Display $0 or negative value without error
- Note: Liabilities are out of scope for v1, but handle gracefully if manually entered as negative asset

### Edge Case: AI Q&A Out of Scope Question
**Scenario:** User asks "Should I buy Tesla stock?"
**Expected Behavior:**
- Return: "I cannot provide investment advice. Please consult a financial advisor."
- Log question for compliance review

### Edge Case: User Links Same Account Twice
**Scenario:** User accidentally links the same Schwab account twice.
**Expected Behavior:**
- Detect duplicate (same account number or institution ID)
- Show error: "This account is already linked."
- Prevent duplicate linkage

### Edge Case: Market Data Provider Outage
**Scenario:** Market data API is down; cannot fetch prices.
**Expected Behavior:**
- Use last known prices with timestamp
- Display banner: "Market data delayed. Last updated [timestamp]."
- Do not block user from viewing portfolio

### Edge Case: User Has No Linked Accounts
**Scenario:** New user, no accounts linked yet.
**Expected Behavior:**
- Show empty state: "Link your first account to see your net worth."
- Display clear CTA button: "Link Account"

### Edge Case: Scenario Simulation on 100% Manual Assets
**Scenario:** User has only manually entered assets (no market-linked).
**Expected Behavior:**
- Show message: "Scenario simulations apply to market-linked assets only. You have no linked accounts."
- Disable simulation UI until at least 1 account is linked

### Failure Mode: OAuth Token Expired
**Impact:** User cannot sync accounts.
**Mitigation:**
- Detect expired token on sync attempt
- Prompt re-authentication with clear messaging
- Do not delete historical data

### Failure Mode: LLM API Rate Limit or Outage
**Impact:** AI Q&A unavailable.
**Mitigation:**
- Show error: "AI assistant is temporarily unavailable. Please try again."
- Allow user to continue using other features (dashboard, allocation)

### Failure Mode: Database Unavailability
**Impact:** Entire system unusable.
**Mitigation:**
- Implement database replication and failover
- Show maintenance page if DB is down
- Alert engineering team via monitoring (PagerDuty, etc.)

---

## 10. Acceptance Criteria

### AC-1: User Onboarding
- [ ] User can register with email and password
- [ ] User receives email verification link
- [ ] User can enable MFA (TOTP or SMS)
- [ ] User can login with MFA code

### AC-2: Account Linking
- [ ] User can link at least one of: Schwab, Fidelity, or Merrill Lynch
- [ ] User can link at least one bank account
- [ ] User sees "Connected" status for successfully linked accounts
- [ ] User can unlink an account without data loss for other accounts

### AC-3: Manual Asset Entry
- [ ] User can add a manual asset (Real Estate, PE, VC, Art, Other)
- [ ] User can edit a manual asset
- [ ] User can delete a manual asset
- [ ] Manual assets are clearly marked as "Manually Entered" in UI

### AC-4: Net Worth Dashboard
- [ ] Dashboard displays total net worth as a single $ value
- [ ] Dashboard shows net worth change over 1 day, 1 week, 1 month, 1 year
- [ ] Dashboard displays a line chart of net worth over time
- [ ] Net worth updates after account sync or manual asset change

### AC-5: Asset Allocation
- [ ] Asset allocation view shows pie chart with: Equity, Fixed Income, Real Estate, Alternatives, Cash
- [ ] Asset allocation view shows percentages that sum to 100%
- [ ] User can drill down into each asset class to see holdings
- [ ] Geographic exposure (US vs International) is displayed

### AC-6: Scenario Simulation
- [ ] User can run a "Market Drop" scenario (-20%)
- [ ] User can run an "Interest Rate Change" scenario (+2%)
- [ ] Scenario results show projected net worth and asset allocation changes
- [ ] User can view history of last 10 simulations

### AC-7: Liquidity Analysis
- [ ] Liquidity view shows "Immediate", "30 days", "90 days" cash availability
- [ ] Liquidity amounts are displayed in $ and % of net worth
- [ ] Illiquid assets (PE, VC, Real Estate) are excluded from liquidity calculations

### AC-8: AI Q&A
- [ ] User can ask: "What is my exposure to US equities?" and receive accurate answer
- [ ] User can ask: "How liquid am I in 90 days?" and receive accurate answer
- [ ] User can ask: "What if markets drop 20%?" and receive scenario-based answer
- [ ] AI responses include disclaimer: "This is educational information, not investment advice."
- [ ] AI responses show explainability (data sources cited)
- [ ] AI refuses to answer advisory questions (e.g., "Should I buy X stock?")

### AC-9: Data Refresh
- [ ] User can manually trigger sync for a linked account
- [ ] Sync completes within 60 seconds for up to 10 accounts
- [ ] Last sync timestamp is displayed for each account
- [ ] Partial sync failures show actionable error messages

### AC-10: Security & Compliance
- [ ] All data is encrypted at rest (AES-256)
- [ ] All API calls use HTTPS (TLS 1.3)
- [ ] MFA is enforced for all users
- [ ] Session times out after 30 minutes of inactivity
- [ ] Privacy policy is displayed on signup
- [ ] All AI responses are logged for audit

### AC-11: Performance
- [ ] Dashboard loads in < 3 seconds for users with up to 10 accounts
- [ ] Scenario simulation returns results in < 2 seconds
- [ ] AI Q&A responds in < 5 seconds

### AC-12: Usability
- [ ] UI feels "premium" and "minimal" (validated via design review)
- [ ] UI does not resemble retail investment apps (validated via design review)
- [ ] UI is fully functional on desktop browsers: Chrome, Safari, Firefox, Edge

---

## 11. Open Questions

### Business Model
**Q1:** What is the monetization strategy?
- Subscription (monthly/annual)?
- Tiered pricing based on net worth or number of accounts?
- White-label licensing to RIAs or family offices?
- **Impact:** Affects user onboarding flow, billing integration, and feature access control.

### Data Refresh Frequency
**Q2:** How often should linked accounts auto-sync?
- Real-time (expensive, complex)?
- Every 24 hours (standard)?
- Every week (acceptable for HNW who check weekly)?
- User-configurable?
- **Impact:** Affects infrastructure cost, API rate limits, and data freshness.

### Compliance & Legal
**Q3:** Has legal counsel confirmed that:
- Aggregating portfolio data does not require investment advisor registration?
- AI-generated insights qualify as "educational" under SEC/FINRA rules?
- Displaying scenario simulations is compliant?
- **Impact:** Could block launch if not validated. CRITICAL PATH ITEM.

**Q4:** Are there additional compliance requirements for handling PII of HNW individuals?
- **Impact:** May require enhanced security controls or certifications.

### AI Scope & Liability
**Q5:** What is the liability if AI provides incorrect information?
- Should every AI response have a "Report Issue" button?
- Should AI responses be reviewed by compliance before being shown to users (not scalable)?
- **Impact:** Affects product risk and legal exposure.

### MVP Scope
**Q6:** What is the Minimum Viable Product (MVP) for initial launch?
- Is AI Q&A required for MVP, or can it be v1.1?
- Is scenario simulation required for MVP?
- Can we launch with only 1 brokerage integration (e.g., Schwab only)?
- **Impact:** Affects timeline and engineering estimation.

### Success Metrics
**Q7:** What are the quantitative success metrics?
- Weekly active users?
- Average session duration?
- Number of accounts linked per user?
- NPS score?
- Retention rate (% users active after 3 months)?
- **Impact:** Affects analytics instrumentation and product iteration priorities.

### Geographic Scope
**Q8:** Is international expansion planned?
- If yes, which regions (EU, UK, Asia)?
- What are compliance requirements per region?
- **Impact:** Affects data residency, localization, and legal complexity.

### Design System
**Q9:** Has a specific design system or brand identity been defined?
- Custom design or use a premium UI kit (e.g., Tailwind UI, Material Design)?
- **Impact:** Affects frontend development timeline.

### Third-Party Data Aggregation
**Q10:** Has a data aggregation provider been selected?
- Plaid (broad coverage, HNW support unclear)?
- Yodlee (enterprise focus)?
- Direct integrations (most control, highest effort)?
- Hybrid approach?
- **Impact:** Affects integration complexity, cost, and reliability.

### Offshore Accounts
**Q11:** Are offshore accounts definitively out of scope, or "deferred to v2"?
- If v2, what is the priority timeline?
- **Impact:** Affects architecture (multi-currency support, international APIs).

### Liabilities
**Q12:** Are liabilities (mortgages, loans, margin debt) in scope for v1?
- If yes, how are they tracked (manual entry, linked, or both)?
- If no, is this explicitly communicated to users?
- **Impact:** Affects net worth calculation logic and user expectations.

---

## Revision History
- **v1.0** (2026-01-06): Initial executable specification derived from draft PRD notes.

---

## Appendix: Terminology
- **HNW (High Net Worth):** Individuals with liquid assets > $1M (industry standard).
- **AIF:** Alternative Investment Fund (e.g., hedge funds, private equity).
- **PE:** Private Equity.
- **VC:** Venture Capital.
- **SEC:** U.S. Securities and Exchange Commission.
- **FINRA:** Financial Industry Regulatory Authority.
- **MFA:** Multi-Factor Authentication.
- **TOTP:** Time-Based One-Time Password (e.g., Google Authenticator).
- **RIA:** Registered Investment Advisor.
- **SOC 2 Type II:** Security audit standard for service providers.

---

**END OF SPECIFICATION**
