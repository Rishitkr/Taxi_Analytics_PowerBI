# Delhi Taxi Fare Analytics Dashboard — Power BI

![Overview](images/taxi_overview.png)

## Overview

This project delivers a multi-page operational analytics dashboard built on a Delhi taxi ride dataset containing **~150K booking records** spanning the full year 2024. The dashboard goes beyond surface-level KPIs — it combines advanced DAX calculated columns (customer segmentation, driver performance scoring, revenue tiering) with time intelligence measures to surface actionable patterns in ride completion, cancellation behavior, payment preferences, and service quality.

The analysis is designed to support both operational decision-making (reducing cancellations, improving driver performance) and strategic decisions (peak hour pricing, customer retention programs).

---

## Business Questions Answered

- What percentage of rides are actually completing, and who is responsible for cancellations — drivers or customers?
- Which vehicle types generate the most revenue and cover the most distance?
- When during the day does revenue peak, and how does peak-hour demand compare to off-peak?
- How loyal is the customer base, and what share qualifies as VIP or repeat riders?
- Which payment methods dominate, and does distance category affect revenue per km?

---

## Dataset

| Property | Detail |
|----------|--------|
| Source | Kaggle — Delhi Taxi Ride Dataset |
| Records | ~150,000 bookings |
| Period | January 2024 – December 2024 |
| Key Columns | `Booking ID`, `Date Time`, `Booking Status`, `Customer ID`, `Vehicle Type`, `Booking Value`, `Ride Distance`, `Payment Method`, `Driver Rating`, `Customer Rating`, cancellation reason columns |
| Vehicle Types | Auto, Bike, eBike, Go Mini, Go Sedan, Premier Sedan, Uber XL |

---

## Data Model & Calculated Columns

Beyond standard cleaning, six calculated columns were engineered to enable richer segmentation:

| Column | Logic |
|--------|-------|
| `Revenue_Tier` | Categorizes booking value into Premium, High, Medium, Low |
| `Payment_Category` | Groups methods into Digital (UPI, wallets), Card, Cash, Other |
| `Is_Peak_Hour` | Flags rides between 6–9 AM or 5–9 PM as peak |
| `Distance_Category` | Short (0–5 km), Medium (5–15 km), Long (15–30 km), Extra Long (30+ km) |
| `Driver_Performance_Category` | Excellent / Good / Average / Needs Improvement based on rating + cancellation count |
| `Customer_Segment` | VIP (>30 rides, high spend), Loyal, Regular, Occasional |
| `Day_Part` | Morning, Afternoon, Evening, Night |

---

## DAX Measures

| Category | Measures |
|----------|----------|
| **Bookings** | Total Bookings, Total Cancelled, Cancel Percentage |
| **Service Quality** | Service Quality Score (driver rating + completion score composite) |
| **Customer** | Customer Retention Rate, Orders per Customer |
| **Revenue** | Revenue per KM, Peak Hour Revenue Index, Rolling 7-Day Revenue, Revenue Momentum (QoQ %) |

---

## Dashboard Pages

### 1. Overall Performance
**KPIs:** Total Bookings `105.2K` (filtered view) · Booking status breakdown across Completed, Cancelled by Driver, Cancelled by Customer, No Driver Found, Incomplete

Monthly booking trend from January–September 2024, and a booking status donut showing `61.92%` completed vs `18.06%` cancelled by driver — immediately surfacing the driver cancellation problem.

![Overall Performance](images/taxi_overview.png)

---

### 2. Vehicle Type Analysis
Comparison across all 7 vehicle types — Auto, Bike, eBike, Go Mini, Go Sedan, Premier Sedan, Uber XL — on four metrics: Total Booking Value, Average Distance Travelled, Success Booking Value, and Total Distance Travelled.

Auto leads with `13M` total booking value and `601.79K` km total distance. Success booking values are tightly clustered across vehicle types (25.72–26.34), suggesting consistent per-ride pricing regardless of vehicle category.

![Vehicle Type](images/taxi_vehicle_type.png)

---

### 3. Revenue Analysis
Top bookings by Booking ID, payment method revenue breakdown (UPI dominates at `~25M`, followed by Cash at `~12M`), and daily ride distance trend across January–February — showing consistent daily volume of 6K–9K km with no major outliers.

![Revenue](images/taxi_revenue.png)

---

### 4. Cancellation Analysis
**KPIs:** Cancellation Rate `25%` · Driver-cancelled bookings `35.4K` · Customer-cancelled bookings `8.9K` · Other `22K`

Driver cancellation reasons are evenly split across: customer-related issues, excess passengers, personal/car issues, and customer coughing. Customer cancellation reasons include: driver asked to cancel (22.86%), wrong address (22.86%), change of plans (21.89%), driver not moving (21.73%), AC not working (10.66%).

![Cancellation](images/taxi_cancellation.png)

---

### 5. Ratings
Customer and driver rating totals broken down by vehicle type. Auto leads with `101.93K` customer ratings and `98.00K` driver ratings. Uber XL has the lowest volume (`12.26K` / `11.80K`), consistent with its lower total bookings share.

![Ratings](images/taxi_ratings.png)

---

### 6. Summary
**KPIs:** Service Quality Score `77.05` / 154.10 · Customer Retention Rate `30.24%` · Revenue per KM `3.86M` · Premium Peak Hour Index `72.53%`

Evening dominates day-part revenue, followed by Morning. Premium tier leads revenue by tier, with Low tier contributing minimally. Medium distance rides generate the highest revenue per KM. Monthly and weekly booking trends show stable demand with no major seasonal dip.

Filterable by Vehicle Type, Payment Category, and Day Part.

![Summary](images/taxi_summary.png)

---

## Key Findings

- **Driver cancellations are a critical operational risk** — drivers cancelled 18% of total bookings vs. only 7% by customers, meaning the platform is losing nearly 1 in 5 rides due to supply-side failures
- **62% ride completion rate** — out of ~150K bookings, only around 93K rides were successfully completed, pointing to significant revenue leakage
- **UPI is the dominant payment channel** — accounting for roughly double the revenue of Cash, confirming a digitally-active user base
- **Peak hours drive 72.53% of premium revenue** — the Premium Peak Hour Index confirms strong demand concentration in morning and evening commute windows
- **Customer retention stands at 30.24%** — roughly 1 in 3 customers books multiple rides, leaving significant room for loyalty program investment
- **Auto is the highest-revenue vehicle type** — generating `13M` in total booking value and covering the most total distance (`601.79K` km)

---

## Tools Used

- **Power BI Desktop** — Data modeling, DAX, Power Query, Visualization
- **Power Query (M)** — ETL, data type correction, column standardization
- **DAX** — Calculated columns for segmentation + business measures + time intelligence

---

## Repository Structure

```
delhi-taxi-analytics-powerbi/
├── images/
│   ├── taxi_overview.png
│   ├── taxi_vehicle_type.png
│   ├── taxi_revenue.png
│   ├── taxi_cancellation.png
│   ├── taxi_ratings.png
│   └── taxi_summary.png
├── DelhiTaxiDashboard.pbix
└── README.md
```

---

*Built by [Rishit Kumar](https://github.com/Rishitkr)*  
*Reference: ["Build an Industry-Level Taxi Fare Dashboard in Power BI"](https://youtu.be/mp-5RPTAYFY?si=VXAERSRfYbaXv2t0) — Sheryians AI School*
