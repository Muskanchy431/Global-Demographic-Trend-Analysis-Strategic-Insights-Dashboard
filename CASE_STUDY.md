# Case Study: Global Demographic Trends (1960–2024)

**Context:** Prodigy InfoTech Data Science internship, Task 1 (July 2025). This case study was written up afterwards from the data in this repo.
**Question:** How has world population grown, where is growth concentrated, and what does that mean for long-term market planning?

## Data
- `population.csv`: World Bank "Population, total" (`SP.POP.TOTL`), 266 rows × yearly columns 1960–2024.
- The file mixes **217 countries** with **49 regional / income-group aggregates** (e.g. "World", "Sub-Saharan Africa"). Aggregates were separated from countries before ranking, otherwise regions appear as "countries" and double-count people.
- Source link: _add World Bank URL_

## Key findings
| Finding | Evidence |
|---|---|
| World population grew 2.7x | 3.02B (1960) → 8.14B (2024), about 1.56% a year |
| Growth is slowing every decade | 1.99% a year (1960s) → 1.52% (1990s) → 1.16% (2010s) → 0.90% (2020–24) |
| Growth peaked early | Fastest single year was 1963 (2.14%); 2024 was 0.96% |
| India overtook China in 2021 | 2024: India 1.451B vs China 1.409B; China's population peaked in 2021 |
| Growth is regionally uneven | Sub-Saharan Africa grew 2.75% a year (228M → 1,291M, now 15.9% of the world) vs Europe & Central Asia 0.52% |
| Fastest-growing large countries (>1M in 1960) | Saudi Arabia 4.3%, Côte d'Ivoire 3.4%, Niger 3.2%, Yemen 3.2%, Kenya 3.2% a year |
| Some populations are shrinking | 34 of 217 countries have fewer people in 2024 than in 2010; long-run decliners include Bulgaria, Latvia, Ukraine |
| Biggest absolute additions since 1960 | India +1.01B, China +742M, Pakistan +206M |

## Method
Cleaned and reshaped wide year columns, separated countries from aggregates, computed compound annual growth rates (CAGR) by decade, region and country, and ranked countries with a >1M population floor to avoid tiny-island distortion.

## Limitations
- Total population says nothing about income or purchasing power.
- Growth includes migration; the dataset does not separate births from migration (for example Saudi Arabia).
- Figures are historical; this is not a forecast.
