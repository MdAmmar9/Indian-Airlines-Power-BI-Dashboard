# Indian Airlines Analysis Dashboard: Project Documentation

**Author:** Md Ammar | **Tool:** Power BI Desktop | **Data:** 40,000 flights, Jan 2023 – Oct 2026

---

## 1. Overview
This project analyses flight-level data of five Indian airlines (IndiGo, Air India, SpiceJet, Akasa Air, Star Air). The goal is to help a business reader quickly see which airlines carry the most passengers, which earn the most, how customers rate them, and which routes and airports are busiest.

The report has two pages:

| Page | Purpose |
|---|---|
| **Dashboard** | Airline-level performance: KPIs, flight share, ratings, finances and monthly passenger trend |
| **Route & City Analysis** | Airport-level view: busiest origin and destination airports and cities |

## 2. Data Source
- **File:** `Indian_Airlines_Dataset.xlsx`
- **Sheet `Flight_Data`:** 40,000 rows and 38 columns, one row per flight
- **Sheet `Aircraft_Images`:** one aircraft image link per airline, used for the images in the report
- **Column groups:**
  - *Flight:* Flight_ID, Flight_Number, Date, Airline, Aircraft_Model, Route, Distance_km
  - *Airports:* origin and destination airport, city and region
  - *Timing:* Scheduled and Actual Departure, Flight_Duration_Min, delays, On_Time_Flag, Cancelled_Flag
  - *Passengers:* Seat_Capacity, Passengers, Load_Factor_Pct
  - *Finance:* Average_Ticket_Fare_INR, Revenue_INR, Operating_Cost_INR_Est, Estimated_Profit_INR
  - *Environment:* Fuel_Used_Litres_Est, Fuel_Efficiency_L_per_100km_Est, CO2_Emissions_Tonnes_Est
  - *Customer:* Customer_Rating, Customer_Complaints, Baggage_Issues
- Fuel, CO₂, operating cost and profit values are estimates.

## 3. Objectives
1. Compare airlines on traffic, revenue, profit and cost.
2. Understand customer satisfaction by airline.
3. Find seasonal patterns in passenger traffic.
4. Measure seat utilisation and fuel efficiency.
5. Identify the busiest departure and arrival airports.

## 4. KPIs (card visuals)
| KPI | What it tells you |
|---|---|
| Total Flights | Number of flights operated |
| Seat Capacity | Total seats offered |
| Total Passengers | Passengers carried |
| Fuel Efficiency | Litres used per 100 km (lower is better) |
| Average Flight Duration | Mean flight time in minutes |
| CO₂ per Passenger | Emissions per passenger |

## 5. Visuals and Why Each Was Chosen
| Visual | Fields used | Why |
|---|---|---|
| Donut chart | Airline, flight count | Shows each airline's share of total flights |
| Bar chart | Airline, Customer_Rating | Easy ranking of satisfaction across airlines |
| Clustered column chart | Airline, Revenue, Operating Cost, Estimated Profit | Puts the three money measures side by side for each airline |
| Line chart | Month, Passengers, by Airline | Shows the monthly pattern and seasonality |
| Table (origin) | Origin airport, origin city, flight count | Ranks busiest departure airports |
| Table (destination) | Destination airport, destination city, flight count | Ranks busiest arrival airports |
| Aircraft image | Aircraft_Image_URL | Shows the selected airline's aircraft |

## 6. Interactivity (Slicers)
| Slicer | Use |
|---|---|
| Airline | Focus on one airline or compare several |
| Month | Filter to one or more months |
| Year (from departure date) | Compare 2023, 2024, 2025 and 2026 |

All visuals and KPI cards respond to these slicers.

## 7. Business Questions and Findings
Figures use the full dataset with no slicer applied.

| # | Question | Finding |
|---|---|---|
| 1 | Which airline has the most passengers? | IndiGo, about 1.99M, with Air India close behind at about 1.89M |
| 2 | Flights per airline? | IndiGo 16,075; Air India 9,210; SpiceJet 7,122; Akasa Air 4,816; Star Air 2,777 |
| 3 | Customer ratings? | Air India 4.15, IndiGo 4.07, Akasa Air 3.96, Star Air 3.84, SpiceJet 3.62 |
| 4 | Revenue and profit? | Air India leads: about ₹1,517 cr revenue and ₹1,170 cr profit. Star Air is the only airline with a loss (about −₹58 cr) |
| 5 | Operating costs? | IndiGo has the highest cost (about ₹588 cr). Air India's cost is lower (about ₹347 cr) despite higher revenue |
| 6 | Peak months? | May, then April and March |
| 7 | Seat utilisation? | About 81.6% overall (5.61M passengers on 6.87M seats) |
| 8 | Fuel efficiency? | Air India best (about 240 L/100 km), Star Air weakest (about 324 L/100 km) |
| 9 | Busiest departure airports? | Bagdogra, Biju Patnaik (Bhubaneswar), Chhatrapati Shivaji Maharaj (Mumbai) |
| 10 | Busiest arrival airports? | Trivandrum, Chennai, Kempegowda (Bengaluru) |

## 8. Key Takeaways
- IndiGo wins on volume, but Air India wins on value: fewer flights, similar passengers, more revenue and lower cost.
- Smaller airlines such as Star Air struggle with profitability and fuel efficiency.
- Travel demand is highest in spring (March to May).
- Seat utilisation of about 82% leaves some room to improve load factor.

## 9. Limitations
- 2026 data ends on 29 October, so 2026 totals are not comparable with full years.
- Several financial and environmental columns are estimated, so conclusions are indicative.
- Airport rankings use flight counts, not passenger counts.

## 10. What I Learned / Next Steps
_Write 3-4 lines in your own words here, for example the DAX measures you wrote, challenges you faced, and what you would add next (e.g. delay and on-time analysis, cancellation analysis, route profitability)._

## 11. Files
| File | Description |
|---|---|
| `Dashboard_AirIndia.pbix` | Power BI report |
| `Indian_Airlines_Dataset.xlsx` | Source data |
| `screenshots/` | Dashboard images |
