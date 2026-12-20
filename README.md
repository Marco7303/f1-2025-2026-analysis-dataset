# Formula 1 analysis dataset, 2025–2026

897 driver–race records from 43 Grand Prix, covering all 24 races in 2025 and the first 19 races in 2026 through 1 November. Grand Prix results only.

## Files

| File | Rows | Contents |
| --- | ---: | --- |
| [F1_Merged_Stage3_2025_2026.csv](F1_Merged_Stage3_2025_2026.csv) | 897 | Final analysis dataset, one row per driver per race. |
| [F1_RaceResults_2025_2026_clean.csv](F1_RaceResults_2025_2026_clean.csv) | 897 | Starting positions, results, points and race status. |
| [F1_RaceCalendar_2025_2026.csv](F1_RaceCalendar_2025_2026.csv) | 43 | Race dates, local start times and circuits. |
| [F1_RaceWeather_2025_2026.csv](F1_RaceWeather_2025_2026.csv) | 43 | Estimated weather by race. |
| [F1_TeamMapping_2025_2026.csv](F1_TeamMapping_2025_2026.csv) | 21 | Team names and IDs by season. |
| [F1_TeamFinance_2025_clean.csv](F1_TeamFinance_2025_clean.csv) | 10 | Estimated 2025 valuations and FY2024 revenue and operating profit in USD millions. |

## Join keys

- Race results → calendar on `Season` and `Track` → weather on `Race ID`.
- Race results → team mapping on `Season` and `Team` → team finances on `Team ID`.
- The merged file has one row per `Race ID` and `Driver`.

## Sources

- toUpperCase78. [2025 results](https://github.com/toUpperCase78/formula1-datasets/blob/master/Formula1_2025Season_RaceResults.csv) · [2026 results](https://github.com/toUpperCase78/formula1-datasets/blob/master/Formula1_2026Season_RaceResults.csv) · [2025 calendar](https://github.com/toUpperCase78/formula1-datasets/blob/master/Formula1_2025Season_Calendar.csv) · [Upstream licence](https://github.com/toUpperCase78/formula1-datasets/blob/master/LICENSE.md)
- Formula 1. [2026 calendar](https://www.formula1.com/en/racing/2026) · [2026 start times](https://www.formula1.com/en/latest/article/official-grand-prix-start-times-for-2026-f1-season-confirmed.2UgPfArqH76tzlOYh21jSG)
- Open-Meteo. [Historical Forecast API](https://open-meteo.com/en/docs/historical-forecast-api)
- Sportico. [2025 team valuations](https://d3data.sportico.com/F1Valuations/F1ValuationsList2025.html) · [Published coverage](https://www.blackbookmotorsport.com/news/f1-team-valuations-ferrari-mercedes-red-bull-mclaren-november-2025/)
