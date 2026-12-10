<div align="center">

# 🚗 Insurance Claims: Fraud Analysis

### *Where does fraud hide in 1,000 auto insurance claims?*

![Excel](https://img.shields.io/badge/Excel-Pivot_Tables-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![Dashboard](https://img.shields.io/badge/Interactive-Dashboard-0078D4?style=for-the-badge)
![Records](https://img.shields.io/badge/Claims-1,000-orange?style=for-the-badge)
![Fraud Rate](https://img.shields.io/badge/Fraud_Rate-24.7%25-red?style=for-the-badge)

</div>

---

## 📌 Overview

An Excel-based fraud analysis of **1,000 auto insurance claims**. The workbook turns raw claim records into an **interactive dashboard** that shows which claim characteristics are most associated with reported fraud, so reviewers can prioritise where to look first.

**Core question:** *Which incident, customer and claim attributes separate fraudulent claims from legitimate ones?*

---

## 📊 Headline KPIs

| 💰 Total Claimed | 📄 Claims | 📈 Avg Claim | 🚩 Fraud Rate | 🔍 Fraud Cases | 💸 Fraud Amount |
|:---:|:---:|:---:|:---:|:---:|:---:|
| **52.8M** | **1,000** | **52,762** | **24.7%** | **247** | **14.89M** |

---

## 🔎 Key Findings

> **1. Severity is the strongest signal.**
> Claims with **Major Damage** show a **60.5%** fraud rate, against 12.9% for Total Loss, 10.7% for Minor Damage and 6.7% for Trivial Damage.

> **2. Collisions are riskier than thefts and parked-car claims.**
> Single Vehicle Collision (**29.0%**) and Multi-vehicle Collision (**27.2%**) sit well above Parked Car (**9.5%**) and Vehicle Theft (**8.5%**).

> **3. Fraudulent claims are larger.**
> Average claim: **60,302** (fraud) vs **50,289** (non-fraud). Fraud makes up 24.7% of claims but about **28%** of total claimed value.

> **4. Occupation and age show moderate variation.**
> `exec-managerial` has the highest rate (**36.8%**); `adm-clerical`, `other-service` and `priv-house-serv` are lowest (about **17%**). Age 50+ is highest (**29.9%**), 40-49 lowest (**23.0%**).

> **5. Some factors barely move the needle.**
> Time of day (24-25% in every bucket) and police report availability (23-26%) show little difference, so they are weak standalone indicators.

> **6. Vehicle damage dominates claim cost.**
> Vehicle claims account for **71.9%** of total claim value, with injury (14.1%) and property (14.0%) far behind.

---

## 🗂️ Workbook Structure

| Sheet | Purpose |
|---|---|
| 🎛️ **Insurance Dashboard** | Interactive view: 6 charts (5 bar, 1 pie) plus slicers for filtering |
| 🧮 **Analysis** | 18 pivot tables and KPI calculations that feed the dashboard |
| 🗃️ **Data** | 1,000 claim records, 46 columns (raw + engineered fields) |
| 🔗 **Lookups** | Severity → review priority mapping |

### Dashboard visuals

- Fraud rate by **incident type**
- Fraud rate by **incident severity**
- Fraud rate by **insured occupation**
- Fraud rate by **age group**
- Fraud rate by **time of day**
- **Claim components** share (injury / property / vehicle)

### Review priority lookup

| Severity | Review Priority |
|---|:---:|
| Major Damage | 🔴 High |
| Total Loss | 🟡 Medium |
| Minor Damage | 🟢 Low |
| Trivial Damage | 🟢 Low |

---

## 🧱 Data Dictionary

**Original fields** (customer, policy, incident and claim details)

| Group | Columns |
|---|---|
| 👤 Customer | `age`, `months_as_customer`, `insured_sex`, `insured_education_level`, `insured_occupation`, `insured_hobbies`, `insured_relationship`, `insured_zip` |
| 📋 Policy | `policy_number`, `policy_bind_date`, `policy_state`, `policy_csl`, `policy_deductable`, `policy_annual_premium`, `umbrella_limit` |
| 💥 Incident | `incident_date`, `incident_type`, `collision_type`, `incident_severity`, `authorities_contacted`, `incident_state`, `incident_city`, `incident_location`, `incident_hour_of_the_day`, `number_of_vehicles_involved`, `property_damage`, `bodily_injuries`, `witnesses`, `police_report_available` |
| 💵 Claim | `total_claim_amount`, `injury_claim`, `property_claim`, `vehicle_claim` |
| 🚘 Vehicle | `auto_make`, `auto_model`, `auto_year` |
| 🎯 Target | `fraud_reported` |

**Engineered fields** (added for analysis)

| Column | Description |
|---|---|
| `Fraud Flag` | 1 if fraud was reported, 0 otherwise (the average of this column gives the fraud rate) |
| `Claim Size` | Claim amount bucket (Small / Medium / Large / Very Large) |
| `Age Group` | Under 30, 30-39, 40-49, 50+ |
| `Time of Day` | Morning, Afternoon, Evening, Night (derived from incident hour) |
| `Weekday` | Day of the week of the incident (abbreviated Azerbaijani labels) |
| `Policy Age (months)` | Age of the policy at the time of the incident |
| `Fraud Amount` | Claim amount when fraud was reported, otherwise 0 |

---

## 🛠️ How to Use

1. Open `insurance_claims_analysis.xlsx` in **Microsoft Excel** (desktop recommended, since slicers and pivot tables work best there).
2. Go to the **Insurance Dashboard** sheet.
3. Click the **slicers** to filter and watch every chart update.
4. Open **Analysis** to inspect the pivot tables behind each visual.
5. Refresh pivots via **Data → Refresh All** if you edit the **Data** sheet.

---

## 💡 Suggested Next Steps

- 🔗 Test **combinations** (e.g. Major Damage × Single Vehicle Collision) rather than single factors
- 🧪 Check whether differences are statistically significant before acting on small segments (several occupation groups have only 53-93 claims)
- 🤖 Build a simple scoring or classification model using the engineered fields
- 🐍 Reproduce the analysis in **Python** or **Power BI** for comparison

---

## ⚠️ Notes

- Fraud rate is the share of claims flagged `Fraud` in `fraud_reported`; it reflects **reported/flagged** fraud, not proven fraud.
- Findings are descriptive. Association with fraud does not imply causation.

---

<div align="center">

**Author:** Günel Xəlilli
*Data Analytics · Excel · Pivot Tables · Dashboarding*

⭐ *If you found this useful, feel free to star the repo.*

</div>
