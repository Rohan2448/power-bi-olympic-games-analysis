# Analysis of Olympic Games (1896–2016)

An interactive Power BI report that explores Olympic athletes, medals, sports and countries from 1896 to 2016.

**[View the live report](https://app.powerbi.com/view?r=eyJrIjoiN2M3MDFlZTEtNzdjNS00ODVlLWIyOTgtOWIxMjJhZTI0OTg5IiwidCI6IjkxMWFiMzZiLWVjMGUtNGM5Ny04ZjJlLWVlNWY5NTQ3MzRmMiJ9)**

> [!TIP]
> **▶️ Play the video for a quick tour of the report**

https://github.com/user-attachments/assets/66f8bb8f-1b3f-4a3b-9b3e-6dfa8d3ccd8e

## Project overview
The Olympics have grown from 12 countries in 1896 to over 200 today. This project looks at who competes, where they come from and how medals are won. It answers questions such as:

- Which sports have the most athletes?
- How has the share of female athletes changed over time?
- How has the number of participating countries grown?
- Which countries have the most athletes, and how do their medal rates compare?
- Which athletes have won the most medals?

## Key insights derived
- **Growth:** The number of participating countries rose from 12 in 1896 to 204 in 2016.
- **Gender:** Female athletes made up 2% of participants in 1900 and 38% by around 2000.
- **Sports:** Over the 120 years from 1896 to 2016, athletics has the most athletes (22,053), followed by swimming (8,761) and rowing (7,684).
- **Countries:** Over the same period, the USA has the most athletes (9,652), followed by Germany (7,541).
- **Medals:** Michael Phelps is the most decorated Olympian in the dataset, with 28 medals.

## Report pages
The report has two pages: a summary of the key insights and a detailed table of the Olympic athletes.

**Summary page**

![Summary page](Images/report-screenshot-olympic-games-summary.jpg)

**Details page**

![Details page](Images/report-screenshot-olympic-games-details.jpg)

## Dataset
[120 years of Olympic history](https://mavenanalytics.io/data-playground/120-years-of-olympic-history), from Maven Analytics. Athlete-level results from 1896 to 2016, in two files: athlete events and country definitions. The NOC code SGP was mapped to SIN so Singapore's athletes match the country table.

## Data model
The flat files were reshaped into a star schema. The fact table has one row per athlete, per event, per Games, so an athlete who competes in two events at the same Games appears twice.

- `fact_athlete_game_event`
- `dim_athlete`
- `dim_games`
- `dim_event`
- `dim_country`

Team names are kept in the fact table, because one country (NOC) can have several teams. All relationships are one-to-many with single-direction filtering.

**Semantic model**

![Semantic model](Images/semantic-model-screenshot-olympic-games.jpg)

## DAX measures
**% of Female Athletes:** The percentage of athletes who are female, based on the current filters.
```dax
% of Female Athletes =
DIVIDE ( [Number of Female Athletes], [Number of Athletes] )
```

**% of Male Athletes:** The percentage of athletes who are male, based on the current filters.
```dax
% of Male Athletes =
DIVIDE ( [Number of Male Athletes], [Number of Athletes] )
```

**All Medals Won:** Counts every gold, silver and bronze medal won by athletes. Team events count once per team member.
```dax
All Medals Won =
COUNTROWS (
    FILTER (
        fact_athlete_game_event,
        fact_athlete_game_event[medal] IN { "Gold", "Silver", "Bronze" }
    )
)
```

**Medal Win Percentage:** The share of athlete participations that won a medal.
```dax
Medal Win Percentage =
DIVIDE ( [All Medals Won], COUNTROWS ( fact_athlete_game_event ) )
```

**Number of Athletes:** Counts the distinct athletes in the current selection. An athlete who competed in several events or Games is counted once.
```dax
Number of Athletes =
DISTINCTCOUNT ( fact_athlete_game_event[athlete_id] )
```

**Number of Distinct Events:** Counts the distinct events in the current selection. An event held at several Games is counted once.
```dax
Number of Distinct Events =
DISTINCTCOUNT ( fact_athlete_game_event[event_id] )
```

**Number of Female Athletes:** Counts the distinct female athletes in the current selection.
```dax
Number of Female Athletes =
CALCULATE (
    DISTINCTCOUNT ( fact_athlete_game_event[athlete_id] ),
    dim_athlete[gender] = "F"
)
```

**Number of Male Athletes:** Counts the distinct male athletes in the current selection.
```dax
Number of Male Athletes =
CALCULATE (
    DISTINCTCOUNT ( fact_athlete_game_event[athlete_id] ),
    dim_athlete[gender] = "M"
)
```

**Number of Participating Countries:** Counts the distinct regions that took part, based on the current filters. NA and blank values are excluded.
```dax
Number of Participating Countries =
COUNTROWS (
    FILTER (
        SUMMARIZE ( fact_athlete_game_event, dim_country[region] ),
        dim_country[region] <> "NA" && NOT ( ISBLANK ( dim_country[region] ) )
    )
)
```

**Number of Sports:** Counts the distinct sports that have at least one athlete, based on the current filters. Sports with no participations are excluded.
```dax
Number of Sports =
COUNTROWS ( SUMMARIZE ( fact_athlete_game_event, dim_event[sport] ) )
```

## Report features
**Summary page**
- KPIs: total sports, sporting events, athletes, medals and countries
- Participating countries by year, and participation by gender over time
- Top 5 countries by athletes, top 3 sports and top 3 athletes by medals
- Selection Parameter switches the gender chart between % of male and % of female athletes

**Details page**
- Table of Olympic athletes: name, gender, NOC, region, sport, Games and event, plus medal, team, age, height and weight

**Both pages**
- Slicers for country, year range, medal, season and gender, plus a reset button
- Drill through from the summary page to the details page, with a back button to return

## Tools
Power BI Desktop · Power Query · DAX · Power BI Service

---
Created by Rohan Arabatti
