# How Osun Voted: 2022 vs 2026 governorship elections

How did Osun State vote differently in 2026 compared with 2022? A Python analysis of results across all 30 Local Government Areas (LGAs), from data I compiled LGA by LGA from public election records and published reports.

## Key findings

| Measure | 2022 | 2026 |
|---|---:|---:|
| Valid votes | 804,450 | 985,079 |
| Winning margin (votes) | 28,344 | 66,252 |
| Adeleke vote share | 50.14% | 51.88% |
| APC vote share | 46.62% | 45.16% |
| LGAs won by Adeleke / APC | 17 / 13 | 19 / 11 |
| Very close LGA contests | 12 | 8 |

- **Ten of 30 LGAs changed hands:** six moved from APC to Adeleke and four the other way.
- **Third-party support was small, except in Ejigbo**, where ADC took 12.53% against 1.74% statewide.
- **2026 ballot quality:** 2.06% of ballots cast were rejected.

Valid votes rose 22.45%. That is not the same as turnout: comparable 2022 accreditation figures were not available in this dataset.

## Contents

| Path | What it holds |
|---|---|
| [`data/`](data) | Excel workbook with the LGA-level results and supporting tables |
| [`notebook/`](notebook) | Exported notebook (HTML). Download it and open it in a browser to read it |

## Method

Figures were cross-checked across sources, reconciled and validated against statewide totals, then analysed with Python (pandas, NumPy, openpyxl) in Jupyter.

## Status

Analysis complete. A Power BI dashboard is the next stage.
