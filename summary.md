# BNPL Propensity Model — Data Summary

**Date:** 2026-05-20

---

## Data Provided

10 tables across 4 domains. All linked by customer ID (`pl_boostlife_customer_id` = `customerid` = `ccp_customer_id`).

| Domain | Tables | Content |
|---|---|---|
| BNPL Core | 3 | Application status, credit limit, utilization, CCRIS bureau data, contract details |
| BNPL Repayment | 1 | Installment-level scheduled vs actual payments, DPD, late charges |
| E-Wallet | 5 | Payments, deposits, transfers, customer profile, loyalty tier |
| Product | 1 | BNPL product catalog (no customer link) |

**Grain:** Transaction/contract/installment level. Model training grain will be one row per customer-application.

---

## Label

`pl_application_status` from `cleaned_bnpl_onboarded_customers_with_ccris_info`:
- SUCCESS → 1
- FAILED / PENDING → 0

**Open question:** Does FAILED mean credit engine rejection or user abandoned onboarding? These have different feature distributions and the answer affects how we frame the problem.

---

## Features Available (Pre-Application Only)

Only e-wallet and profile tables are usable as features. BNPL tables (limit, utilization, repayment) only exist after onboarding → leakage.

| Source Table | Feature Category | Useful Columns |
|---|---|---|
| `payment_aggregate` | Spend behavior | amount, status, type, category, channel, payment method flag, QR details, merchant outlet ID — ~18 columns |
| `dim_merchant_profile` | Merchant enrichment | industry L1/L2/L3, vertical group, city, state, region, geo coordinates — ~15 columns (joined via outlet ID) |
| `deposit_aggregate` | Wallet funding | amount, method, type, status — ~8 columns |
| `transfer_aggregate` | P2P activity | amount, direction, status — ~5 columns |
| `customerprofile_aggr` | Demographics & profile | tenure, KYC status, device, telco, age, gender, state — ~12 columns |
| `loyalty.customerinfo` | Engagement | loyalty tier level — ~3 columns |
| `account_customer` | Account health | daily status — ~2 columns |

**Total: ~63 columns** before feature engineering. After aggregation and derived features (RFM, velocity, entropy, ratios), expect ~50-80 model input features.

---

## What We Need From Boost

1. **FAILED definition** — credit rejection vs user dropoff?
2. **Data volume** — row counts per table, date range, SUCCESS rate
3. **Known data quality issues** — any columns known to be unreliable?
4. **Access method** — how do we query these tables? (SQL endpoint, data export, etc.)
