# Excel Data Analysis Projects
 
Hands-on Excel tasks and case studies from my Data Analysis diploma (Mazen Analytics).
I'm transitioning from a Computer Science / Big Data background into Data Analysis, and this repo documents what I build along the way.
 
> **Status: work in progress.** I have not finished the Excel course yet and I'm still continuing. This repo shows my progress up to now and will be updated as I complete more tasks.
 
**Tools:** Excel (formulas, Pivot Tables, charts, statistics, Conditional Formatting, Analysis ToolPak)
 
## Tasks
 
| Task | Topic | File | Status |
|---|---|---|---|
| 1 | Data Types | [Task01_Data_Types.xlsx](tasks/Task01_Data_Types.xlsx) | Done |
| 2 | Filters | [Task02_Filters.xlsx](tasks/Task02_Filters.xlsx) | Done |
| 3 | IF Family (IF, SUMIFS, COUNTIFS, AVERAGEIF) | [IF_Family.xlsx](tasks/IF_Family.xlsx) | Done |
| 4 | Lookup Family (VLOOKUP, XLOOKUP, HLOOKUP) | [Lookup_Family.xlsx](tasks/Lookup_Family.xlsx) | Done |
| 5 | Statistics: U.S. Domestic Airfare | [Statistics_Airfare.xlsx](tasks/Statistics_Airfare.xlsx) | Done |
| 6 | EDA: Horizon Hotels Group | [EDA_Horizon_Hotels.xlsx](tasks/EDA_Horizon_Hotels.xlsx) | Done |
| 9 | Patterns & Trends: SmartFacilities | [Task09_Patterns_Trends.xlsx](tasks/Task09_Patterns_Trends.xlsx) | Done |
| 10 | Correlation: SwiftDrop Logistics | [Task10_Correlation_SwiftDrop.xlsx](tasks/Task10_Correlation_SwiftDrop.xlsx) | Done |
 
---
 
## Tasks 1 and 2: Data Types and Filters
 
Foundation tasks on working with Excel data: data types, filtering, and sorting without breaking rows.
 
## Task 3: IF Family (IF / SUMIFS / COUNTIFS / AVERAGEIF)
 
Practice questions on a sales dataset.
 
- Totals, counts and averages with one or more conditions
- Date-range conditions using `">="&DATE(2025,1,1)`
- Choosing the function from the wording of the question (total = SUMIF, count = COUNTIF, average = AVERAGEIF, more than one condition = add `S`)
- `IF` with the right comparison (`>=` for "greater than or equal")
 
```excel
=SUMIFS('Raw Data'!I:I,'Raw Data'!E:E,"South",'Raw Data'!B:B,">="&DATE(2025,1,1),'Raw Data'!B:B,"<="&DATE(2025,12,31))
```
 
## Task 4: Lookup Family (VLOOKUP / XLOOKUP / HLOOKUP)
 
Maintenance Report task (Main Data + Lookup Table).
 
- `VLOOKUP` to fetch the asset name
- `XLOOKUP` to fetch the manufacturer, and fixing a range that "slid" because `$` was missing
- `HLOOKUP` to fetch SLA hours, and fixing a wrong `row_index_num`
- Why XLOOKUP is better than VLOOKUP (no column number, searches in any direction)
 
```excel
=XLOOKUP(C2,'Lookup Table'!$A$2:$A$13,'Lookup Table'!$E$2:$E$13,"not found")
```
 
## Task 5: Statistics Case Study, U.S. Domestic Airfare (2016 to 2025)
 
**Business question:** A procurement manager is preparing a long-term travel agreement and wants a typical annual fare, price stability, unusual years, and a recommendation.
 
| Metric | Value | Formula |
|---|---|---|
| Mean | $353 | `=AVERAGE(B2:B11)` |
| Median | $351 | `=MEDIAN(B2:B11)` |
| Standard deviation (sample) | $32 | `=STDEV.S(B2:B11)` |
| Coefficient of variation | about 9% | `=STDEV.S(B2:B11)/AVERAGE(B2:B11)` |
 
**Findings**
 
- Prices are fairly stable: the standard deviation is only about 9% of the mean.
- Mean and Median are very close ($353 vs $351), so the data is roughly balanced.
- **Outlier:** 2020 ($292.26), below the IQR lower bound (about $299.30), most likely due to COVID-19.
- Prices moved to a higher level after 2022 (average of 2022 to 2025 is about $383), so the 10-year average understates current costs.
 
**Limitation:** values are national averages in current (unadjusted) dollars, not the company's own routes.
 
## Task 6: Exploratory Data Analysis (EDA), Horizon Hotels Group
 
**Business scenario:** Horizon Hotels Group operates four hotels (Cairo, Hurghada, Alexandria, Luxor). Management noticed changes in guest satisfaction, cancellations, booking-channel behavior, and length of stay. As a Junior Data Analyst, I explored the previous year's clean booking data (850 bookings) with **Pivot Tables** and briefed management on where attention is needed.
 
**Key findings**
 
- **Cancellations are concentrated in one hotel.** Red Sea Pearl Resort has 68 of the 152 cancelled bookings (about 45%) and a cancellation rate of about **30%** (68 of 225), versus 12% to 14% at the other three hotels.
- **The Online Travel Agency (OTA) channel is the main source.** OTA accounts for 78 of the 152 cancellations (about 51%) and has a cancellation rate of about **28%**, compared with 9% for Corporate Contracts and 13% to 17% for the other channels. At Red Sea Pearl, about 46% of OTA bookings were cancelled (37 of 81).
- **Guest types behave differently.** Average stay: Family 4.9 nights, Couple 4.2, Group 3.7, Solo 3.2, Business 2.5. Family and Couple guests are the best targets for longer-stay packages.
- **Room preference depends on the purpose of the trip** (completed bookings). Business guests choose Executive Room most (66 of 168, about 39%). Leisure guests are split: Standard 106, Deluxe 105, Family Room 97.
- **Each hotel serves a different segment** (completed bookings):
  - Nile Grand: the business hotel, with about 66% of all Business bookings, 48% of Corporate Contract bookings, and about half of all Executive Rooms.
  - Red Sea Pearl: Leisure (76% of its bookings) and all Honeymoon bookings.
  - Luxor Heritage: Leisure (71%) and all Cultural Tourism bookings.
  - Alexandria Bay: all Family Event bookings.
 
**Why it matters:** The four hotels should not be marketed as one group. Offers should match each hotel's audience, and the cancellation policy and OTA terms at Red Sea Pearl should be reviewed first, since that is where lost revenue is highest.
 
## Task 9: Patterns & Trends, SmartFacilities Management
 
**Business scenario:** SmartFacilities Management manages several large office buildings. Management noticed unusual changes in electricity consumption. I investigated two datasets from different buildings before operational decisions are made.
 
**Dataset A: Nile Business Center (daily readings)**
 
- Consumption is **not random**. It follows a **weekly pattern**: weekdays reach about 2,000 kWh or more (peaking on Wednesday and Thursday), Saturday drops to about 837 to 929 kWh, and Sunday is the lowest at about 583 to 628 kWh. The same cycle repeats every week.
 
**Dataset B: Capital Gate Offices (monthly readings)**
 
- Consumption shows a clear **upward trend**, not a repeating pattern:
  - January 2023: 37,878 kWh, rising to 51,503 kWh in September 2024 (about +36%).
  - Annual total: 501,052 kWh in 2023 and 598,424 kWh in 2024 (about +19.4%).
  - First half of the year: 238,553 kWh (2023), 286,852 kWh (2024), 336,145 kWh (2025).
- Small monthly ups and downs do not change the overall direction.
 
**Pattern vs Trend:** Dataset A is a **pattern** (a fixed weekly cycle that repeats). Dataset B is a **trend** (a sustained rise over the long term).
 
**Recommendations**
 
- Dataset A: plan operations and maintenance around the weekly cycle and reduce load on low-use days.
- Dataset B: review electrical capacity, consider expansion, and investigate what is driving the steady increase.
 
## Task 10: Correlation, SwiftDrop Logistics
 
**Business scenario:** SwiftDrop Logistics provides same-day delivery across several cities. Management saw wide variation in delivery times and asked which operational variables are most strongly associated with **Delivery Time Minutes**.
 
**What I did**
 
- Selected the numeric variables and excluded the ID column
- Built a **Correlation Matrix** (Analysis ToolPak / `CORREL`)
- Turned it into a **Heatmap** with Conditional Formatting (3-color scale fixed at -1 / 0 / +1)
- Read the strength of each relationship: 0.00 to 0.29 weak, 0.30 to 0.69 moderate, 0.70 to 1.00 strong
 
**Findings:** _to be added_
 
---
 
## Skills practiced so far
 
`IF` · `SUMIFS` · `COUNTIFS` · `AVERAGEIF` · `VLOOKUP` · `XLOOKUP` · `HLOOKUP` · Filters and sorting · Pivot Tables · Line charts · `STDEV.S` · `MEDIAN` · `QUARTILE.INC` · `CORREL` · Conditional Formatting · Analysis ToolPak · Outlier detection (IQR) · Pattern vs Trend · Customer segmentation · Turning numbers into business recommendations
 
## Next
 
- Complete the remaining course tasks (starting with Data Visualization) and add them to this repo
- Add the findings for Task 10
 
