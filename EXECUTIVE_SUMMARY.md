# Executive Summary: Wealth Companion Requirements Analysis

**Date:** 2026-01-06
**Project:** Wealth Companion - Financial Co-Pilot for HNW Individuals
**Phase:** Requirements Clarification Complete

---

## Overview

This document summarizes the requirements clarification and edge case analysis for the Wealth Companion product based on the Draft PRD. The comprehensive analysis is available in `REQUIREMENTS_CLARIFICATION.md`.

---

## Key Findings

### ✅ What We Know

1. **Clear Value Proposition**: HNW individuals need holistic view of assets across multiple classes (stocks, MFs, real estate, PE, art, offshore accounts)

2. **Target User Well-Defined**: US-based HNW individuals ($1M+ investable assets assumed), working with private banks/advisors, privacy-sensitive

3. **Core Problems Validated**:
   - No single source of truth for net worth
   - Difficulty answering scenario questions (liquidity, exposure, market impact)
   - Lack of trust in advisor incentives

4. **Differentiation Clear**: Not retail-focused, not bank-driven, premium/minimal UX, accuracy > speed

### ⚠️ Critical Gaps & Risks

#### 🚨 BLOCKER ISSUES - Must Resolve Before Development

1. **Legal/Regulatory Uncertainty** ⚠️ CRITICAL
   - **Issue**: Unclear if providing investment advice (requires SEC registration)
   - **Impact**: Business model may be invalid
   - **Action**: Immediate legal review required
   - **Timeline**: 2-3 weeks

2. **API Access Unvalidated** ⚠️ CRITICAL
   - **Issue**: Assumption that brokerages provide API access not confirmed
   - **Impact**: Core functionality may not be feasible
   - **Action**: Research Schwab, Fidelity, Merrill APIs immediately
   - **Alternatives**: Aggregation services (Plaid, Yodlee) - adds cost

3. **Business Model Undefined** ⚠️ HIGH
   - **Issue**: Pricing, distribution channel, customer acquisition all TBD
   - **Impact**: Can't validate unit economics
   - **Action**: Market research, competitive analysis, pricing strategy

### 📋 Major Decision Points

#### Must Decide Before Development Starts:

| # | Decision | Options | Impact | Urgency |
|---|----------|---------|--------|---------|
| 1 | MVP Scope | Dashboard only vs. Dashboard+AI vs. Full featured | Dev timeline: 3-12 months | HIGH |
| 2 | Platform | Web vs. Mobile vs. Both | Architecture, team skills | HIGH |
| 3 | Data Integration | Build vs. Buy (Plaid/Yodlee) | Cost, control, coverage | HIGH |
| 4 | AI Investment | Core feature vs. Future enhancement | Regulatory risk, differentiation | MEDIUM |
| 5 | Geographic Scope | US only vs. International | Complexity, market size | MEDIUM |

---

## Edge Cases Summary

Identified **24 major edge cases** across 5 categories:

### Top 5 Most Critical Edge Cases:

1. **EC-016: Crossing into Investment Advice** - Regulatory violation risk
   - Mitigation: Content filtering, disclaimers, legal review

2. **EC-010: Leverage and Liabilities** - Net worth calculation incomplete without debts
   - Mitigation: Track liabilities separately, automatic detection + manual entry

3. **EC-001: Missing or Stale Data** - Inaccurate net worth when APIs fail
   - Mitigation: Show last known value with timestamp, clear warnings

4. **EC-011: Illiquid Asset Valuation** - Subjective valuations affect accuracy
   - Mitigation: Show valuation date, multiple methods, confidence levels

5. **EC-015: Liquidity Timeframes** - Complex calculation with many variables
   - Mitigation: Liquidity tiers, lock-up periods, transaction costs

**Full analysis**: 24 edge cases documented with handling strategies in detailed document.

---

## Assumptions Requiring Validation

Identified **23 assumptions** across 5 categories. **Top priorities**:

### Must Validate Immediately:

1. **A-011**: No Investment Advisor registration required (LEGAL - CRITICAL)
2. **A-006**: Major brokerages provide API access (TECHNICAL - CRITICAL)
3. **A-003**: Users willing to pay subscription fee (BUSINESS - HIGH)
4. **A-004**: Users trust digital platform over traditional methods (PRODUCT - HIGH)

### Should Validate Before Architecture:

5. **A-007**: Brokerage APIs provide accurate, real-time data
6. **A-008**: AI can provide explainable financial analysis
7. **A-015**: Direct-to-consumer acquisition is viable
8. **A-022**: Desktop primary, mobile secondary usage pattern

---

## Open Questions

**21 open questions** documented. **Top 10 requiring immediate decisions**:

1. **Q-001**: What is MVP feature set? (Blocks all development)
2. **Q-010**: What legal entity structure and licenses needed? (CRITICAL - legal)
3. **Q-005**: Build integrations or use aggregation service? (Architectural)
4. **Q-004**: Web vs. mobile platform priority? (Architectural)
5. **Q-002**: Is AI core to v1 or future? (Scope & risk)
6. **Q-014**: Pricing model - subscription vs. AUM vs. tiered? (Business model)
7. **Q-007**: Real-time vs. periodic data updates? (Performance & cost)
8. **Q-015**: Customer acquisition - direct vs. through advisors? (Go-to-market)
9. **Q-008**: Which AI/LLM provider to use? (If AI in v1)
10. **Q-018**: Onboarding flow - quick time-to-value vs. thorough setup? (UX)

---

## Risk Assessment

### Critical Risks (Potentially Business-Ending):

| Risk | Probability | Impact | Mitigation Priority |
|------|-------------|--------|---------------------|
| Regulatory compliance failure | Medium | CRITICAL | IMMEDIATE |
| Data security breach | Low | CRITICAL | HIGH |
| API access loss/restriction | Medium | HIGH | HIGH |
| AI hallucination causing user harm | Medium | HIGH | MEDIUM |
| Inaccurate valuations | Medium | HIGH | MEDIUM |

### Moderate Risks:

- User adoption / product-market fit: MEDIUM probability, MEDIUM impact
- Competition from established players: MEDIUM probability, MEDIUM impact
- High customer acquisition cost: MEDIUM probability, MEDIUM impact

---

## Requirements Summary

### Functional Requirements (Clarified):

- **FR-001**: Portfolio Aggregation - Total net worth across asset classes
- **FR-002**: Asset Allocation Visualization - Breakdown by category
- **FR-003**: Scenario Simulation - Model market events
- **FR-004**: Natural Language Queries - AI-powered Q&A (with caveats)
- **FR-005**: Liquid Asset Integration - Brokerages and banks
- **FR-006**: Illiquid Asset Tracking - Manual entry for PE, real estate, art

### Non-Functional Requirements (Clarified):

- **NFR-001**: Security - Enterprise-grade, encryption, MFA, audit logging
- **NFR-002**: Compliance - SEC/FINRA rules, legal review required
- **NFR-003**: UX - Premium, minimal design, accuracy prioritized
- **NFR-004**: Reliability - High accuracy (99.9%+), financial-grade calculations

**Note**: Many specifics still TBD (see Open Questions)

---

## Recommended Next Steps

### Phase 1: Validation (Weeks 1-4)

**Week 1-2: Legal Review** ⚠️ CRITICAL PATH
- Engage legal counsel specializing in FinTech/investment regulation
- Determine: Investment Advisor registration requirement?
- Define: Clear boundaries between information and advice
- Draft: Terms of service, disclaimers, liability limits
- **Deliverable**: Legal opinion letter, compliance requirements doc

**Week 2-3: Technical Validation**
- Research brokerage APIs: Schwab, Fidelity, Merrill, Vanguard
- Evaluate aggregation services: Plaid, Yodlee, MX (pricing, coverage, reliability)
- Prototype AI Q&A: Test explainability with target queries
- Assess market data: Providers, costs, licensing terms
- **Deliverable**: Technical feasibility report

**Week 3-4: User Research**
- Interview 10-15 target HNW individuals
- Validate: Problem resonance, willingness to use digital tool
- Test: Mockups, information architecture, feature priorities
- Understand: Existing workflows, tool usage, pain points
- **Deliverable**: User research report, validated personas

**Week 4: Competitive Analysis**
- Deep dive: Personal Capital, Addepar, Empower, Kubera, Wealthfront
- Analyze: Features, pricing, target users, strengths/weaknesses
- Identify: Differentiation opportunities, market gaps
- **Deliverable**: Competitive landscape report

### Phase 2: Definition (Weeks 5-7)

**Week 5: MVP Scope Definition**
- Answer Q-001: Define v1 feature set based on validation findings
- Create: Prioritized feature roadmap (v1, v2, v3)
- Estimate: Development timeline, team requirements, costs
- **Deliverable**: MVP Requirements Document, project plan

**Week 6: Architecture Design**
- Answer Q-004, Q-005, Q-007, Q-009: Platform, integration approach, update frequency, infrastructure
- Design: System architecture, data flows, security architecture
- Select: Technology stack, third-party services
- **Deliverable**: Technical Architecture Document

**Week 7: Business Model & GTM**
- Answer Q-014, Q-015, Q-016, Q-017: Pricing, acquisition, advisor relationship, trial
- Define: Unit economics (CAC, LTV, target ratios)
- Plan: Go-to-market strategy, marketing channels
- **Deliverable**: Business Model Canvas, GTM Plan

### Phase 3: Development (Week 8+)

- Begin development based on approved MVP spec
- Continue legal/compliance work in parallel
- Plan beta testing with target users

---

## Success Criteria (To Be Finalized)

### User Metrics:
- Weekly active users: TBD % target
- "Source of truth" measurement: NPS, trust surveys
- User sentiment: "Feel more in control" - before/after surveys

### Product Metrics:
- Data accuracy: Within TBD % of actual net worth
- Portfolio completeness: Capture TBD % of user's total wealth
- Data freshness: TBD % updated within 24 hours

### Business Metrics:
- Month 3 retention: TBD % target
- CAC, LTV, LTV/CAC ratio: TBD based on business plan
- MRR/ARR growth: TBD milestones

---

## Resource Requirements (Estimated)

### Immediate (Validation Phase):
- Legal counsel: $20-50K for initial review
- User research: $10-20K (recruiting, incentives, tools)
- Technical prototyping: 1-2 engineers, 2-3 weeks
- Competitive intelligence: Tools, subscriptions ~$5K

### Development Phase (Estimate):
- Engineering team: 3-5 engineers (full-stack, backend, security)
- Product/Design: 1 PM, 1 designer
- Compliance: Part-time/consultant
- Infrastructure: $5-15K/month (AWS/GCP + services)
- Timeline: 4-8 months to MVP depending on scope

---

## Key Constraints

1. **Regulatory**: Cannot provide personalized investment advice
2. **Accuracy**: HNW users demand high accuracy - can't launch "good enough"
3. **Privacy**: Enterprise-grade security non-negotiable
4. **Budget**: Assumed startup constraints (validate actual budget)
5. **Time-to-Market**: Competitive pressure (assumed)

---

## Critical Path Items

**These items block all subsequent work:**

1. ✋ **Legal opinion on regulatory requirements** - 2-3 weeks
2. ✋ **API access validation** - 1-2 weeks
3. ✋ **User research validation** - 2-3 weeks
4. ✋ **MVP scope decision** - Requires 1-3 above

**Cannot start development until these are resolved.**

---

## Conclusion

The Draft PRD provides a solid vision and target user definition. However, **significant work remains before development can begin**:

### Strengths of Current PRD:
- Clear problem definition and value proposition
- Well-defined target user (HNW individuals)
- Realistic assessment of constraints (privacy, compliance, UX expectations)
- Appropriate non-goals (not replacing advisors, not mass market)

### Gaps Identified:
- **CRITICAL**: Legal/regulatory compliance path undefined
- **CRITICAL**: Technical feasibility unvalidated (API access)
- **HIGH**: Business model and unit economics undefined
- **HIGH**: Many product decisions TBD (MVP scope, platform, integrations)
- **MEDIUM**: Success metrics need quantification

### Recommended Approach:

**DO NOT BEGIN DEVELOPMENT** until completing Phase 1 validation (4 weeks). The regulatory and technical unknowns present too much risk.

**Invest in validation first:**
- Legal review: ~$30-50K, 2-3 weeks
- User research: ~$15-20K, 2-3 weeks
- Technical prototyping: ~$20-30K (eng time), 2-3 weeks
- **Total validation investment: ~$65-100K, 4-6 weeks**

This upfront investment will:
- Validate business model viability (regulatory compliance feasible?)
- Confirm technical feasibility (APIs available?)
- Validate product-market fit (users want this?)
- Enable accurate MVP scoping and costing

**Alternative (Higher Risk)**: Proceed with prototyping and user testing in parallel with legal review. Risk: May build product that can't launch due to regulatory issues.

---

## Next Meeting Agenda

**Proposed Discussion Topics:**

1. **Legal Review**: When can we engage counsel? Budget approval?
2. **Technical Validation**: Assign engineer to research APIs this week?
3. **User Research**: Can we recruit 10-15 target users? How?
4. **MVP Scope**: Initial thoughts on v1 feature set?
5. **Budget & Timeline**: What's realistic for validation phase?
6. **Decision Authority**: Who makes key product/business decisions?

---

## Appendices

- **Full Analysis**: See `REQUIREMENTS_CLARIFICATION.md` (47 pages)
  - 6 functional requirements detailed
  - 4 non-functional requirements detailed
  - 24 edge cases with mitigation strategies
  - 23 assumptions requiring validation
  - 21 open questions
  - 10 risk assessments
  - Complete success criteria framework

- **Source**: `Draft_PRD_Notes.docx`

---

**Document Prepared By**: Claude (Requirements Analysis)
**Date**: 2026-01-06
**Status**: DRAFT - Awaiting Stakeholder Review
**Next Review**: After Phase 1 validation complete

---

**Questions or concerns? Key decisions needed urgently?**
**Contact project stakeholders to schedule requirements review meeting.**
