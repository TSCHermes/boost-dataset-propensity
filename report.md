# BNPL Propensity Model — Dataset & Feature Engineering Report

**Author:** AI Engineering
**Date:** 2026-05-20
**Dataset:** Boost BNPL Propensity (`boost_dataset_propensity`)

---

## 1. Data Overview

10 tables across 4 domains, linked by customer ID (`pl_boostlife_customer_id` = `customerid` = `ccp_customerid`).

| Domain | Tables | Row Grain |
|---|---|---|
| BNPL Core | 3 | Customer-application / customer-day |
| BNPL Repayment | 1 | Contract-installment |
| E-Wallet | 5 | Transaction / customer-day / customer |
| Product Catalog | 1 | Product |

---

## 2. Table Inventory

### 2.1 BNPL Core

#### `cleaned_bnpl_cust_limit_utilization`
- **Description:** Daily credit limit utilization per customer
- **Key columns:** `pl_boostlife_customer_id`, `pl_application_id`, `lms_merchant_id`, `approved_final_limit_amount`, `utilized_limit_amount`, `report_year/month/day`
- **⚠️ LEAKAGE** — only exists after BNPL approval. Not usable as feature.

#### `cleaned_bnpl_onboarded_customers_with_ccris_info`
- **Description:** Onboarded BNPL customers enriched with credit bureau (CCRIS) data
- **Key columns:** `pl_application_status` (SUCCESS/FAILED/PENDING), `pl_application_onboarding_date`, `cde_final_limit_amount`, `cde_final_limit_riskgrade`, `cde_policy_group_name`, `cde_final_limit_source`, `cde_source_open_lending`, `bureau_class` (THIN/THICK), `report_date`
- **`pl_application_status` = LABEL.** All other columns are post-approval → leakage.

#### `cleaned_lmsv2_my_bnpl_loans`
- **Description:** BNPL contract/loan-level transactions
- **Key columns:** `contract_id`, `product_id`, `product_name`, `product_class`, `approved_financing_amount`, `financing_amount`, `selling_price`, `profit_amount`, `interest_rate_per_month`, `tenure`, `wakalah_amount`, `contract_status`, `contract_status_description`, `contract_date`, `effective_disbursement_date`, `email_encrypted`
- **⚠️ LEAKAGE** — only exists after onboarding.

### 2.2 BNPL Repayment

#### `raw_lmsv2_my_bnpl_repayment`
- **Description:** Installment-level repayment records (scheduled vs actual)
- **Key columns:** `repayment_schedule_id`, `rs_pay_id`, `shouldberepaidon`, `amount_rs`, `principalpart_rs`, `interestpart_rs`, `charges`, `late_charges`, `fact_pay_id`, `fact_id`, `payment_date`, `amount_repaid`, `principal_repaid`, `interest_repaid`, `charges_repaid`, `late_charges_repaid`, `payment_status`, `payment_status_description`, `payment_delay_in_days`, `dpd`, `report_year/month/day`
- **⚠️ LEAKAGE** — only exists after loan disbursement. Useful for post-onboarding credit risk model, NOT propensity.

### 2.3 Product Catalog

#### `paylater_client_product_map`
- **Description:** BNPL product catalog
- **Key columns:** `client_id`, `client_name`, `product_name`, `product_type` (SYARIAH_MODEL), `product_class_type` (INSTALMENT), `product_default_tenure`, `product_default_timeunit`, `product_external_sub_merchant_id`, `product_status`
- **⚠️ Not directly useful** for propensity — no customer link.

### 2.4 E-Wallet (✅ USABLE AS FEATURES)

#### `payment_aggregate`
- **Description:** All wallet payment transactions
- **Key columns:** `vtc_id`, `vtc_datecreated`, `vtc_amount`, `vtc_status`, `vtc_type`, `vtc_subtype`, `vtc_category`, `vtc_subcategory`, `vtc_sourcename`, `vtc_description`, `customerid`, `vtm_account_id`, `vtm_additionaldata_outletid`, `additionaldata_qrdetail_*`, `additionaldata_ispaylater`, `additionaldata_isboostcard`, `additionaldata_paymentchannel`
- **Feature potential:** HIGH — spend behavior, merchant diversity, channel preference, BNPL usage flag

#### `dim_merchant_profile`
- **Description:** Merchant/outlet reference data
- **Key columns:** `outlet_id`, `registered_name`, `outlet_name`, `terminal_status`, `profile_status`, `account_status`, `merchant_type`, `merchant_category`, `business_industry_level_1/2/3`, `industry_sector`, `key_vertical_group`, `key_vertical`, `bnm_industry_lvl1/2/3`, `outlet_address_*`, `outlet_city/state/region/postal_code`, `business_address_*`, `mdr_rate`, `partnership_type`, `partnership_tracking`, `merchantaccountid`, `geo_geohash`, `geo_formatted_address`, `geo_route`, `geo_sub_locality/locality/state/postcode/boundary/lat/long`, `geo_poi_type`
- **Feature potential:** MEDIUM — enriches payment data with merchant category / industry / location

#### `deposit_aggregate`
- **Description:** Wallet top-up transactions
- **Key columns:** `accountid`, `category`, `subcategory`, `type`, `subtype`, `description`, `status`, `amount` (in cents), `datecreated`, `customerid`, `wallet_type`, `add_money_type`
- **Feature potential:** HIGH — funding behavior indicates financial activity level

#### `transfer_aggregate`
- **Description:** Wallet P2P transfer transactions
- **Key columns:** `type` (INDIVIDUAL), `category` (BOOST-MY), `amount` (in cents, negative = sent), `status`, `datecreated`, `category` (TRANSFER), `subtype` (P2P), `description` (recipient name), `customerid`
- **Feature potential:** MEDIUM — P2P activity = engagement depth

#### `customerprofile_aggr`
- **Description:** Customer profile / KYC data
- **Key columns:** `ccp_customerid`, `ccp_datecreated`, `ccp_device_uid`, `ccp_device_uidtype`, `ccp_mobiles_telco_merchantname`, `ccp_mobiles_telco_servicetype`, `ccp_mobiles_status`, `vac_category`, `vac_kycstatus`, `vac_status`, `vac_type`, `vac_profile_country`, `vac_profile_yob`, `vac_profile_gender`, `vac_profile_idtype`, `current_state_location`, `ic_state_location`
- **Feature potential:** HIGH — demographics, tenure, KYC, device, telco

#### `account_customer`
- **Description:** Daily wallet account status snapshots
- **Key columns:** `accountid`, `datecreated`, `status`
- **Feature potential:** LOW-MEDIUM — account health over time

#### `loyalty.customerinfo`
- **Description:** Customer loyalty program data
- **Key columns:** `id`, `customerid`, `customerboostmissionid`, `datecreated`, `leveldisplayname`, `leveldownassessmentdate`, `levelname`, `levelnumber`
- **Feature potential:** MEDIUM — loyalty tier = engagement signal

---

## 3. Label Definition

**Target:** `pl_application_status` from `cleaned_bnpl_onboarded_customers_with_ccris_info`

| Value | Meaning | Encoding |
|---|---|---|
| SUCCESS | Customer onboarded BNPL | 1 |
| FAILED | Application failed | 0 |
| PENDING | Still pending | Exclude or treat as 0 |

**⚠️ Important caveat:** `FAILED` conflates two scenarios:
1. Customer was credit-rejected by the engine
2. Customer started but didn't complete onboarding

These have different feature distributions. Recommend clarifying with Boost which `FAILED` dominates, or filtering to credit-approved applicants only for a "willingness to complete" model.

---

## 4. Feature Engineering Blueprint

### 4.1 Wallet Spend Features (from `payment_aggregate`)

| Feature | Description |
|---|---|
| `spend_count_30d/60d/90d` | Number of transactions in last N days |
| `spend_sum_30d/60d/90d` | Total spend amount in last N days |
| `spend_avg_ticket` | Average transaction amount |
| `spend_std_ticket` | Std dev of transaction amounts |
| `spend_max_ticket` | Largest single transaction |
| `days_since_last_spend` | Recency |
| `spend_velocity_slope` | Linear slope of monthly spend (last 3 months) |
| `unique_merchant_count` | Number of distinct merchants |
| `merchant_entropy` | Shannon entropy of merchant category distribution |
| `unique_category_count` | Number of distinct spend categories |
| `online_ratio` | Fraction of online vs offline transactions |
| `qr_txn_ratio` | Fraction of QR-code payments |
| `card_pay_ratio` | Fraction of card vs wallet payments |
| `bnpl_pay_ratio` | Fraction of payments already using BNPL (elsewhere) |
| `top_category` | Most frequent merchant category |
| `top_category_freq` | Frequency of top category |
| `dow_entropy` | Day-of-week distribution entropy |
| `hour_mean` / `hour_std` | Mean and std of transaction hour |
| `txn_gap_mean` / `txn_gap_median` / `txn_gap_std` | Time-between-transactions statistics |

### 4.2 Wallet Funding Features (from `deposit_aggregate`)

| Feature | Description |
|---|---|
| `deposit_count_30d/90d` | Number of top-ups |
| `deposit_sum_30d/90d` | Total top-up amount |
| `deposit_avg` | Average top-up amount |
| `deposit_frequency` | Days between deposits |
| `deposit_to_spend_ratio` | Deposits / Spends (transactor vs saver) |
| `unique_deposit_methods` | Number of distinct deposit channels |
| `primary_deposit_type` | Most used deposit method |

### 4.3 Transfer Features (from `transfer_aggregate`)

| Feature | Description |
|---|---|
| `transfer_count_90d` | Number of P2P transfers |
| `transfer_sum_sent_90d` | Total sent |
| `transfer_sum_received_90d` | Total received |
| `transfer_net_90d` | Net flow (received - sent) |
| `unique_transfer_counterparties` | Number of distinct recipients |

### 4.4 Profile Features (from `customerprofile_aggr`)

| Feature | Description |
|---|---|
| `wallet_tenure_days` | Days since `ccp_datecreated` |
| `wallet_tenure_bucket` | Binned tenure (0-30d, 31-90d, 91-180d, 180d+) |
| `kyc_status` | KYC verification status (encoded) |
| `is_prepaid` | Prepaid (1) vs postpaid (0) |
| `telco` | Mobile carrier (encoded) |
| `age` | Derived from `vac_profile_yob` |
| `age_bucket` | Binned age groups |
| `gender` | M/F/Unknown |
| `state_current` | Current state |
| `state_ic` | IC address state |
| `state_mismatch` | Current state ≠ IC state (1/0) |
| `has_device` | Device ID present (1/0) |

### 4.5 Loyalty Features (from `loyalty.customerinfo`)

| Feature | Description |
|---|---|
| `loyalty_level` | Numeric tier level |
| `loyalty_level_name` | Tier name (encoded) |
| `days_in_level` | Days since assigned to current tier |

### 4.6 Account Health Features (from `account_customer`)

| Feature | Description |
|---|---|
| `account_active_ratio` | Fraction of days account was active |
| `account_status_latest` | Most recent account status |

---

## 5. Modeling Recommendations

### 5.1 Algorithm
- **Start with:** XGBoost or LightGBM (handles mixed feature types, missing values, non-linear relationships)
- **Consider:** Logistic regression as baseline (interpretable, fast)
- **If calibrated probabilities matter:** Add Platt scaling or isotonic regression on top

### 5.2 Class Imbalance
- BNPL onboarding rate likely 5-15% → imbalanced
- Use `scale_pos_weight` (XGBoost) or `class_weight='balanced'` (sklearn)
- Evaluate with **PR-AUC** and **calibration curves**, not just ROC-AUC
- Avoid blind SMOTE — temporal data makes synthetic sampling risky

### 5.3 Temporal Validation
- **Do NOT do random train/test split** — leaks future information
- Train on applications from earlier months, test on later months
- Example: Train Jan-Jun, Test Jul-Dec
- All feature aggregations must use data **strictly before** `pl_application_onboarding_date`

### 5.4 Feature Selection
- Use SHAP-based selection over correlation filtering
- Remove features with >80% missing rate
- Check for multicollinearity (VIF or correlation matrix)

### 5.5 Uplift Modeling (Phase 2)
- Standard propensity: "Will they onboard?"
- Uplift: "Will they onboard *because* we offered/promoted BNPL?"
- Separates natural converters from persuadables
- Use T-learner or S-learner on top of base classifier
- Requires randomized treatment/control data (ask Boost if they have campaign data)

### 5.6 Evaluation Metrics
| Metric | Why |
|---|---|
| PR-AUC | Better than ROC-AUC for imbalanced data |
| Calibration curve | Business needs reliable probability thresholds |
| Top-decile lift | "If we target top 10%, how much better than random?" |
| Feature importance (SHAP) | Explainability for stakeholders |

---

## 6. Data Quality Concerns

| Issue | Tables Affected | Mitigation |
|---|---|---|
| Missing demographics (YoB, gender) | `customerprofile_aggr` | Impute as "unknown" category; don't drop |
| `bureau_class` = THIN for most | BNPL core | Expected — most Boost users are thin-file |
| `additionaldata_ispaylater` may be sparse | `payment_aggregate` | Check prevalence; may not be useful if <1% |
| Merchant profile has dirty fields (`approval_status` = XXX) | `dim_merchant_profile` | Drop or clean |
| Amount in cents (deposit) vs ringgit (BNPL) | Cross-domain | Standardize units before joining |
| `email_encrypted` is PII | BNPL loans | Don't use as feature; drop from pipeline |

---

## 7. Join Strategy

```
payment_aggregate.customerid
    = deposit_aggregate.customerid
    = transfer_aggregate.customerid
    = customerprofile_aggr.ccp_customerid
    = account_customer.accountid (check mapping)
    = loyalty.customerinfo.customerid
    = cleaned_bnpl_onboarded_customers_with_ccris_info.pl_boostlife_customer_id
```

- Aggregate wallet tables to **customer level** first (with time-window filters)
- Then join to BNPL application table on customer ID
- Use `pl_application_onboarding_date` as the cutoff — only include wallet data **before** this date
- Join `dim_merchant_profile` to `payment_aggregate` on `vtm_additionaldata_outletid = outlet_id` for merchant category enrichment

---

## 8. Suggested Development Phases

| Phase | Scope | Deliverable |
|---|---|---|
| **P1** | EDA + baseline logistic regression | Feature importance, baseline PR-AUC |
| **P2** | Full feature engineering + XGBoost | Optimized model, SHAP analysis |
| **P3** | Calibration + threshold tuning | Production-ready scoring pipeline |
| **P4** | Uplift modeling (if treatment data exists) | Persuadable segment identification |
