# BNPL Propensity Model — Project Summary

**Date:** 2026-05-20
**Prepared for:** Management Review

---

## What We're Building

A machine learning model that predicts **how likely a Boost e-wallet user is to sign up for BNPL (Buy Now Pay Later)**.

**Business use case:** Identify high-propensity users to target with BNPL offers, improving conversion rates and reducing acquisition cost.

---

## What Data We Have

Boost provided **10 tables** covering the full customer journey:

| Data Domain | What It Contains |
|---|---|
| **BNPL applications** | Who applied, approved/rejected, credit limit, product details |
| **BNPL repayments** | Payment history, late payments, defaults |
| **E-wallet transactions** | Every payment, top-up, and transfer |
| **Customer profiles** | Age, location, KYC status, phone carrier, loyalty tier |
| **Merchant data** | Store categories, locations, industries |

**Scale:** Transaction-level data (millions of rows) that gets aggregated to **one row per customer**.

---

## How The Model Works (Simple Version)

```
Past wallet behavior  →  ML model  →  BNPL propensity score (0-100%)
(spending, top-ups,                        │
 transfers, profile)                       ▼
                                    Target users above
                                    threshold for BNPL offer
```

**Input features (~50+):**
- Spending patterns — how much, how often, where they shop
- Wallet funding — how they top up, how regularly
- Account maturity — how long they've been a Boost user
- Demographics — age, location, phone plan type
- Engagement — loyalty tier, P2P transfers, transaction diversity

**Output:** A score from 0 to 1 for each customer. Higher = more likely to onboard BNPL.

**Label (what we predict from):** Historical BNPL application outcomes (SUCCESS vs FAILED).

---

## What We Can Deliver

| Phase | What | Timeline |
|---|---|---|
| **1 — Baseline** | Simple model to establish performance benchmark | Week 1-2 |
| **2 — Full model** | Optimized model with all feature engineering | Week 3-4 |
| **3 — Production** | Calibrated scoring pipeline ready for deployment | Week 5-6 |

**Success metric:** If we target the top 20% of scored users, how much better is that than random targeting? (Industry standard: 2-3x lift is good.)

---

## Key Risks & Mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| **Low onboarding rate** (possibly 5-15%) | Harder to learn patterns from few positives | Use appropriate evaluation metrics and class balancing |
| **Label ambiguity** — FAILED could mean credit-rejected OR user dropped off | Model conflates two different behaviors | Clarify with Boost which scenario dominates |
| **Data leakage** — accidentally using future data to predict past | Inflated performance that won't hold in production | Strict temporal train/test split; only use pre-application data |
| **Missing data** — demographics often incomplete | Reduced feature coverage | Treat "missing" as its own category; don't drop rows |

---

## What We Need From Boost

1. **Clarification on `FAILED` applications** — credit rejection vs user dropoff?
2. **Volume stats** — how many applications, what's the SUCCESS rate?
3. **Campaign/treatment data** — have any BNPL promotion experiments been run? (Enables uplift modeling in Phase 4)
4. **Data freshness** — what's the latest data available? Any known quality issues?

---

## Next Steps

1. Confirm label definition with Boost (question above)
2. Run exploratory data analysis (distributions, missing rates, class balance)
3. Build baseline model and report initial performance
4. Iterate on feature engineering and model tuning
