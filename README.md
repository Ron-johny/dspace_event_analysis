# When dSPACE needs its demo hardware most

A Power BI analysis of dSPACE's public event calendar. It answers one question a demo team has to plan for: how many events run at the same time, and when?

![Report page](report.png)

## Key findings

- **Six events run in parallel in calendar week 24 (8 to 14 June 2026)**: three in Germany and three in the USA.
- **June is the busiest month**, with 10 of the 36 events and 30 of the 105 event days.
- **October has only four events**, but they last 18 days in total, which makes it the second-busiest month by days.

## Data

36 trade fairs and conferences from April 2026 to January 2027, collected from the Events and Trade Shows pages on dspace.com (international, US and UK versions). Each event has its name, dates, city and country, plus an event type and topic that I classified from a fixed list of categories.

## How it works

1. **Power Query**: fixes the date types and adds each event's length in days and a region column.
2. **Data model**: a calendar table (one row per day, with ISO calendar weeks) connected to the events by start date.
3. **DAX measures**:
   - `Events`: number of events
   - `Event Days`: total length of all events in days
   - `Events Running`: events that overlap a period, so an event counts in every week it runs, not only the week it starts
   - `Peak Parallel Events`: the highest weekly value of `Events Running`

```dax
Events Running =
VAR FirstDay = MIN ( 'Date'[Date] )
VAR LastDay  = MAX ( 'Date'[Date] )
RETURN
    CALCULATE (
        COUNTROWS ( tblEvents ),
        REMOVEFILTERS ( 'Date' ),
        tblEvents[start_date] <= LastDay,
        tblEvents[end_date]   >= FirstDay
    )
```

## Files

| File | Content |
| --- | --- |
| `dSPACE_Events_Report.pbix` | The Power BI report (open with Power BI Desktop, free) |
| `dspace_events.xlsx` | The event data |
| `dSPACE_Event_Workload.pdf` | The report page as PDF |
| `dSPACE_Demo_Hardware_Writeup.pdf` | Half-page summary of the findings |

## Limits

The public calendar does not cover January to mid-April 2026 and does not say which demo hardware each event needs, so the analysis counts events, not equipment.

Tools: Excel, Power Query, Power BI, DAX
