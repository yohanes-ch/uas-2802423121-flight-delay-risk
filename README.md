# uas-2802423121-flight-delay-risk

# Pre-Departure Flight Arrival Delay Risk & OCC Decision Support

- **Name:** Yohanes Chandra
- **NIM:** 2802423121
- **Class:** LA 18
- **Course:** Enterprise Analytics (ISYS6933003) — BINUS University

## Project Summary
Late flight arrivals (15 minutes or more behind schedule) create a chain reaction for commercial airlines—messing up aircraft rotations, crew schedules, gate assignments, and passenger connections. This project looks at 539,747 U.S. domestic flights from January 2025 to help an Airline Operations Control Center (OCC) Manager spot high-risk flights before takeoff. After cleaning the raw data and building strictly pre-departure features, I mapped out where delays pile up across carriers, hubs, and departure hours, trained two classification models using a time-based split (Jan 1–24 for training, Jan 25–31 for testing), and ran a cost-benefit simulation to find the best risk cutoff. Even without live weather feeds, targeting just the top 0.32% highest-risk flights (predicted probability >= 0.48) captures delays at 2.7x the test-week average and generates an estimated $7,980 in weekly net savings (17.7% ROI) under conservative cost assumptions.

## Dataset Source & License
- **Dataset:** Reporting Carrier On-Time Performance (`T_ONTIME_REPORTING.csv`, January 2025)
- **Source:** U.S. Department of Transportation, Bureau of Transportation Statistics (BTS) — TranStats  
  URL: https://transtats.bts.gov/DL_SelectFields.aspx?QO_fu146_anzr=&gnoyr_VQ=FGJ
- **License:** Public Domain (U.S. Government work; free to use and redistribute with source citation).

## Key Questions
1. **Descriptive:** How do arrival delays (>= 15 minutes) and cancellations vary across U.S. domestic carriers, major hub airports, routes, and scheduled departure time blocks in January 2025?
2. **Predictive:** How well can a machine learning model predict whether a flight will arrive at least 15 minutes late before departure, using only schedule details and historical patterns?
3. **Prescriptive:** At what predicted risk threshold should the OCC Manager step in with pre-departure actions (like turnaround buffers or standby ground crews), and how much delay cost can that policy save under realistic assumptions?

## Interactive Dashboard
- **File path:** `dashboard/dashboard.html`
- **How to view:** Download or clone this repo and open `dashboard/dashboard.html` directly in any browser (Chrome, Edge, Safari, or Firefox). No login or server setup is needed. Screenshots of the main views are also saved in `dashboard/screenshots/`.

## How to Run the Notebook
1. Clone this repository:
   ```bash
   git clone [https://github.com/](https://github.com/)<your-username>/uas-<NIM>-flight-delay-risk.git
   cd uas-<NIM>-flight-delay-risk
