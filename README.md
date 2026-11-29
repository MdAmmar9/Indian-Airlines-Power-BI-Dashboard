# ✈️ Indian Airlines Analysis Dashboard (Power BI)

An interactive Power BI dashboard that turns airline flight data into business insights on traffic, revenue, profit, customer experience and fuel efficiency across major Indian airlines.

![Dashboard Overview](screenshots/01_overview.png)

> 🔗 **Live interactive dashboard:** _paste your Power BI "Publish to web" link here_

---

## 🎯 Project Objective
Transform airline data into meaningful business insights using Power BI by evaluating key operational, financial and customer-related metrics, uncovering performance trends, comparing airline contributions, tracking passenger movements and supporting business planning and decision-making.

## 📦 Dataset
- **File:** `data/Indian_Airlines_Dataset.xlsx`
- **Sheets:** `Flight_Data` (flight-level records) and `Aircraft_Images` (airline aircraft images used in the dashboard)
- **Size:** 40,000 flights, 38 columns
- **Period:** January 2023 – October 2026
- **Airlines:** IndiGo, Air India, SpiceJet, Akasa Air, Star Air
- **Main fields:** airline, aircraft, origin/destination airport and city, distance, flight duration, delays, passengers, load factor, ticket fare, revenue, fuel used, CO₂ emissions, customer rating, complaints, operating cost, estimated profit
- **Note:** Fuel, CO₂, operating cost and profit columns are estimates (marked `_Est` in the data).

## 📊 KPIs
| KPI | Meaning |
|---|---|
| Total Flights | Total flights operated by all airlines |
| Seat Capacity | Total passenger seats available |
| Total Passengers | Total passengers travelled |
| Fuel Efficiency | Fuel efficiency of airline operations |
| Average Flight Duration | Average time taken to complete a flight |
| CO₂ per Passenger | Average carbon emissions per passenger |

## 📈 Visualizations
| Chart | Purpose |
|---|---|
| Donut chart | Flight distribution by airline |
| Bar chart | Customer satisfaction ratings by airline |
| Column chart | Financial performance by airline |
| Line chart | Monthly variation and trend in passenger traffic |
| Table | Origin airports, cities and flight counts |
| Table | Destination airports, cities and flight counts |

## 🎛️ Interactive Slicers
| Slicer | Purpose |
|---|---|
| Month | Filter by month (January to December) |
| Year | Analyse 2023, 2024, 2025 and 2026 |
| Airline | View and compare individual airlines |

## ❓ Business Questions Answered
1. Which airline dominates overall passenger traffic?
2. What is the total number of flights operated by each airline?
3. How do customer ratings vary across airlines?
4. What are the revenue and profit contributions of each airline?
5. How do operating costs compare across airlines?
6. During which months does passenger traffic peak?
7. How efficiently is the available seat capacity being utilised?
8. What is the fuel efficiency across airlines?
9. Which airports record the highest departure traffic?
10. Which airports receive the highest arrival traffic?

## 🔍 Key Insights
_Figures below are from the full dataset (all years, no slicer applied)._

- **Scale:** 40,000 flights carried about **5.61 million passengers** on 6.87 million available seats, an overall **seat utilisation of about 81.6%**.
- **Traffic leader:** **IndiGo** has the most passengers (~1.99M) and by far the most flights (16,075, about 40% of all flights). **Air India** is a close second in passengers (~1.89M) with only 9,210 flights, so it carries more passengers per flight.
- **Revenue and profit:** **Air India** leads on both, with about ₹1,517 crore revenue and ₹1,170 crore estimated profit, ahead of IndiGo (₹1,034 crore revenue, ₹446 crore profit). Air India's operating cost (₹347 crore) is lower than IndiGo's (₹588 crore) despite higher revenue.
- **Loss-making airline:** **Star Air** is the only airline with a negative estimated profit (about −₹58 crore).
- **Customer ratings:** **Air India** is highest (4.15 average), followed by IndiGo (4.07) and Akasa Air (3.96). **SpiceJet** is lowest (3.62).
- **Peak season:** Passenger traffic peaks in **May**, followed by **April** and **March**.
- **Fuel efficiency:** Measured in litres per 100 km, so lower is better. **Air India** is the most efficient (about 240 L/100 km) and **Star Air** the least (about 324 L/100 km).
- **Average flight duration:** about 182 minutes. **Average CO₂:** about 68 kg per passenger.
- **Busiest airports (flight count):** Bagdogra, Biju Patnaik (Bhubaneswar) and Chhatrapati Shivaji Maharaj (Mumbai) lead on departures. Trivandrum, Chennai and Kempegowda (Bengaluru) lead on arrivals.
- **Data note:** 2026 includes data only up to 29 October, so its yearly totals are lower than other years.

## 🛠️ Tools Used
Power BI Desktop · Power Query · DAX · Excel

## 📁 Repository Structure
```
├── README.md
├── Dashboard_AirIndia.pbix              # Power BI report (open in Power BI Desktop)
├── data/
│   └── Indian_Airlines_Dataset.xlsx     # Source data
├── documentation/
│   └── Project_Documentation.pptx               # Project documentation slides
└── screenshots/                         # Dashboard images
```

## ▶️ How to Open
1. Download `Dashboard_AirIndia.pbix`.
2. Open it in **Power BI Desktop** (free, Windows).
3. If prompted, update the data source path to `data/Indian_Airlines_Dataset.xlsx` (Home → Transform data → Data source settings).

## 👤 Author
**Md Ammar** · [LinkedIn](https://www.linkedin.com/in/md-ammar-da) · [GitHub](https://github.com/MdAmmar9)
