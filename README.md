# HR Compensation, Pay Equity & Performance Analytics (Power BI)

An interactive three-page Power BI dashboard analyzing compensation fairness, performance distribution, recruitment channel retention, and workforce attendance across 311 employee records (Dr. Rich Huebner's HR Analytics dataset).

---

## Dashboard Previews

### 1. Compensation & Pay Equity Analysis
![Compensation and Pay Equity Analysis](<Compensation and Pay Equity.png>)

### 2. Performance, Retention & Sourcing Analysis
![Performance, Retention and Sourcing Analysis](<Performance, Retention and Sourcing.png>)

### 3. Workforce Attendance, Tenure & Engagement
![Workforce Attendance, Tenure and Engagement](<Attendance, Tenure and Engagement.png>)

---

## Key Analytical Findings

* **Compensation & Pay Equity:** Average salary is **$69.02K** (median **$62.81K**), with an unadjusted enterprise **Gender Pay Gap of 4.02%** (`95.98%` female-to-male pay ratio) across an active workforce that is **56.04% female**.
* **Pay-for-Performance Alignment:** Average compensation scales upward with performance ratings - from **$59K (`PIP`)** and **$68K (`Fully Meets`)** to **$77K (`Exceeds`)** - though **Sales** exhibits the lowest engagement (`3.80`) despite higher pay (`$69.06K`) than **Production** (`$59.95K`, `4.13` engagement).
* **Turnover & Sourcing ROI:** Overall attrition sits at **40.15%** (`104` total exits; **33.98%** voluntary, **6.18%** involuntary), led by **Another position** (`20`), **Unhappy** (`14`), and **More money** (`11`). Among channels with `>= 10` hires, **Website (`8.00%`)** and **Employee Referral (`17.54%`)** deliver markedly stronger retention than **Google Search (`88.24%`)** and **Diversity Job Fair (`76.19%`)**.
* **Manager Rating Variance & Span of Control:** Team sizes range from **7 to 22 direct reports** (`4.62` years avg tenure), with notable variance in `Exceeds` vs. `PIP` rating distributions across managers.
* **Attendance & Exit Behavior:** Employees average **10.24 absences**, with **Sales (`11.5`)** leading departments and **Terminated for Cause** staff showing both lower engagement (`3.60`) and higher absenteeism (`11.56`) than active employees (`4.12` engagement, `9.83` absences).

---

## HR Recommendations

1. **Targeted Pay & Engagement Audit in Sales & IT/IS:** Conduct role-level compensation benchmarking within **IT/IS** (`$94.59K` female vs. `$97.06K` male avg) and investigate non-monetary workload/burnout drivers in **Sales** (`3.80` engagement, `11.5` avg absences).
2. **Reallocate Recruiting Spend Toward High-Retention Channels:** Shift sourcing investment toward **Employee Referrals** (`17.54%` attrition) and direct **Website** applications (`8.00%`), while reviewing onboarding and role-expectation alignment for **Diversity Job Fair** and **Google Search** hires.
3. **Manager Calibration & Span-of-Control Support:** Introduce structured performance calibration sessions across managers to ensure consistent rating standards, and review workload support for managers overseeing **20+ direct reports**.
4. **Early Attendance & Engagement Check-Ins:** Flag sustained increases in unplanned absences (`11+` days) alongside engagement dips (`<3.8`) as early indicators for proactive HRBP and manager coaching.

---

## Data Cleaning & Technical Summary

* **Data Hygiene (Power Query):** Trimmed trailing spaces in `Department` and `Sex`, resolved US-locale (`MM/DD/YYYY`) date parsing for `DateofHire` and `DateofTermination`, and imputed missing `ManagerID` values (`null` → `-1`) to preserve 100% headcount integrity.
* **DAX Modeling:** Built dynamic measures for **Voluntary/Involuntary Attrition Rate** (`KEEPFILTERS` / `REMOVEFILTERS`), **Gender Pay Gap (%)**, **Female Representation (%)**, and **Snapshot-Adjusted Tenure**, plus a custom `SWITCH` sort column to resolve `PerfScoreID` inconsistencies.
