## DAX Measures & Business Logic

Created 26 DAX measures to calculate key hospitality metrics, analyse booking performance and track week-on-week changes.

### 1. Revenue & Booking Metrics

| Measure | Business Purpose | DAX |
|---|---|---|
| Revenue | Calculates total realised revenue. | `Revenue = SUM(fact_bookings[revenue_realized])` |
| Total Bookings | Counts the total number of bookings. | `Total Bookings = COUNT(fact_bookings[booking_id])` |
| Total Capacity | Calculates the total available room capacity. | `Total Capacity = SUM(fact_aggregated_bookings[capacity])` |
| Total Successful Bookings | Calculates the total successful bookings. | `Total Successful Bookings = SUM(fact_aggregated_bookings[successful_bookings])` |
| Total Cancelled Bookings | Counts bookings with Cancelled status. | `Total cancelled bookings = CALCULATE([Total Bookings], fact_bookings[booking_status] = "Cancelled")` |
| Total Checked Out | Counts bookings with Checked Out status. | `Total Checked Out = CALCULATE([Total Bookings], fact_bookings[booking_status] = "Checked Out")` |
| Total No Show Bookings | Counts bookings where customers neither cancelled nor checked out. | `Total no show bookings = CALCULATE([Total Bookings], fact_bookings[booking_status] = "No Show")` |

### 2. Hotel Performance Metrics

| Measure | Business Purpose | DAX |
|---|---|---|
| Occupancy % | Calculates successful bookings as a percentage of total room capacity. | `Occupancy % = DIVIDE([Total Successful Bookings], [Total Capacity], 0)` |
| ADR | Calculates the average revenue per booking. | `ADR = DIVIDE([Revenue], [Total Bookings], 0)` |
| RevPAR | Calculates revenue generated per available room. | `RevPAR = DIVIDE([Revenue], [Total Capacity])` |
| Realisation % | Calculates the percentage of bookings remaining after cancellations and no-shows. | `Realisation % = 1 - ([Cancellation %] + [No Show rate %])` |
| Average Rating | Calculates the average customer rating. | `Average Rating = AVERAGE(fact_bookings[ratings_given])` |
| Cancellation % | Calculates cancelled bookings as a percentage of total bookings. | `Cancellation % = DIVIDE([Total cancelled bookings], [Total Bookings])` |
| No Show Rate % | Calculates no-show bookings as a percentage of total bookings. | `No Show rate % = DIVIDE([Total no show bookings], [Total Bookings])` |

### 3. Room & Booking Platform Analysis

| Measure | Business Purpose | DAX |
|---|---|---|
| Booking % by Platform | Calculates each booking platform's contribution to total bookings. | `Booking % by Platform = DIVIDE([Total Bookings], CALCULATE([Total Bookings], ALL(fact_bookings[booking_platform]))) * 100` |
| Booking % by Room Class | Calculates each room class's contribution to total bookings. | `Booking % by Room class = DIVIDE([Total Bookings], CALCULATE([Total Bookings], ALL(dim_rooms[room_class]))) * 100` |

### 4. Daily Room Metrics

| Measure | Business Purpose | DAX |
|---|---|---|
| No of Days | Calculates the total number of days in the selected date range. | `No of days = DATEDIFF(MIN(dim_date[date]), MAX(dim_date[date]), DAY) + 1` |
| DBRN | Daily Booked Room Nights – average number of rooms booked per day. | `DBRN = DIVIDE([Total Bookings], [No of days])` |
| DSRN | Daily Sellable Room Nights – average number of rooms available for sale per day. | `DSRN = DIVIDE([Total Capacity], [No of days])` |
| DURN | Daily Utilized Room Nights – average number of successfully checked-out bookings per day. | `DURN = DIVIDE([Total Checked Out], [No of days])` |

### 5. Week-on-Week (WoW) Performance Analysis

Created additional DAX measures to compare the current week's performance against the previous week.

The calculation follows this approach:

- Identify the current week.
- Calculate the current week's KPI.
- Retrieve the previous week's KPI.
- Calculate the percentage change between the two periods.

| Measure | Business Purpose |
|---|---|
| Revenue WoW Change % | Tracks week-on-week revenue growth or decline. |
| Occupancy WoW Change % | Tracks weekly changes in room occupancy. |
| ADR WoW Change % | Tracks weekly changes in average daily room rates. |
| RevPAR WoW Change % | Tracks weekly changes in revenue per available room. |
| Realisation WoW Change % | Tracks weekly changes in booking realisation. |
| DSRN WoW Change % | Tracks weekly changes in daily sellable room nights. |

**DAX calculation pattern used:**

```dax
Revenue WoW change % =
VAR selv =
    IF(
        HASONEFILTER(dim_date[wn]),
        SELECTEDVALUE(dim_date[wn]),
        MAX(dim_date[wn])
    )
VAR revcw =
    CALCULATE(
        [Revenue],
        dim_date[wn] = selv
    )
VAR revpw =
    CALCULATE(
        [Revenue],
        FILTER(
            ALL(dim_date),
            dim_date[wn] = selv - 1
        )
    )
RETURN
    DIVIDE(revcw, revpw, 0) - 1
```

The same calculation pattern was applied to Occupancy %, ADR, RevPAR, Realisation % and DSRN by replacing the Revenue measure with the respective KPI measure.

**Note:** The week-on-week calculations use the week number (`wn`) to identify the previous week. This implementation assumes consecutive week numbers within the reporting period.

---

These measures form the foundation of the dashboard and help convert raw booking data into meaningful hospitality performance indicators.
