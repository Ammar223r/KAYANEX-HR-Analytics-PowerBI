# KAYANEX HR Analytics Portal

An interactive **Power BI** HR & Payroll analytics portal designed to turn workforce, compensation, and turnover data into executive cost and retention insights.

> **Data Privacy & Confidentiality Notice:** The underlying Excel/source datasets and data-bearing `.pbix` file are **not** included in this repository because they contain real employee records and sensitive organizational/compensation figures subject to strict privacy and confidentiality rules. Only dashboard screenshots, architectural highlights, and analytical methodology are published here.

---

## Dashboard Pages & Preview

### 1. Landing Page (`Home`)

A central navigation hub introducing the **KAYANEX HR Analytics Portal** (_Workforce & Payroll Cost Intelligence_) with direct entry points into the four analytical modules.

![Landing Page](Screenshots/01_Home_Landing_Page.png)

### 2. Executive Overview (`Overview`)

High-level executive view tracking **Total Employees (939)**, **Active Employees (770)**, **Avg Cost Per Employee (88.88K)**, **Turnover Rate (18%)**, and **Total Grants (5.99M)**, alongside monthly **Basic vs. Net** salary trends, **Cost by Department**, **Employees by Status** (82% Existing vs. 18% Leavers), and **Cost by Location**.

![Executive Overview](Screenshots/02_Executive_Overview.jpg)

### 3. Monthly Payroll (`Payroll`)

Focused compensation analysis covering **Total Basic Salary (61.74M)**, **Total Net Salary (55.49M)**, **Total Bonus Amount (5.75M)**, **Total Social Cost (6.57M)**, and **Bonus to Basic (9.32%)**, paired with monthly Basic vs. Net comparisons, payroll cost component trends, cost breakdown donut visuals, and monthly payroll summary tables.

![Monthly Payroll](Screenshots/03_Payroll_Compensation.jpg)

### 4. Workforce & Grants (`Workforce`)

Deep dive into headcount and cost distribution across **212 Titles** and **5.99M** in grants, featuring hiring/cost trends over time, top job titles by cost, **Location & Department Breakdown**, and an **Employee Cost & Grants Directory**.

![Workforce & Grants](Screenshots/04_Workforce_Headcount.jpg)

### 5. Turnover Analysis (`Turnover`)

Retention and exit intelligence tracking **Leavers Count (169)**, **Retention Rate (82%)**, and **Leavers Cost Impact (6.91M)**, broken down by **Leavers by Reason**, **Monthly Departures Trend**, **Turnover Rate by Department**, and a **Leavers Detail Log**.

![Turnover Analysis](Screenshots/05_Turnover_Retention.jpg)

---

## Key Analytical & Design Highlights

- **Interactive Filtering & Reset:** Dynamic slicers (Department, Status, Location, Title, Hiring Year, Month, Leaving Reason) with one-click **Reset** controls across pages.
- **Custom UI & Navigation:** Consistent dark navy and gold visual hierarchy with persistent left sidebar navigation and modular card layouts.
- **ETL, Data Modeling & DAX:** Structured and cleaned HR/payroll/turnover tables using Power Query, built star/relational modeling in Power BI, and authored DAX measures for headcount, cost averages, payroll ratios, retention, and turnover metrics.

---

## Tools & Stack

- **Power BI Desktop** (Data Modeling, DAX, Interactive Reporting)
- **Power Query** (Data Transformation & Cleaning)
- **UI & Layout Design** (Custom Navigation & High-Contrast Dashboard Theme)
- **Git & GitHub** (Version Control & Documentation)

---

## Confidentiality & Live Walkthrough

- No raw spreadsheets, employee PII/identifiers, or sensitive salary records are shared publicly.
- Live screen-share walkthroughs of the report structure, modeling approach, and DAX logic can be arranged upon request.
