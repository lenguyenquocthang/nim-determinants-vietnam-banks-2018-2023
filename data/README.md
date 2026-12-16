# Data

`panel_27_banks_2018_2023_clean.xlsx`: balanced panel, 27 listed joint-stock commercial banks × 2018–2023 (162 rows).

| Column | Definition |
|---|---|
| `bank`, `year` | Ticker and year |
| `NIM` | Net interest income / average earning assets (%) |
| `CAP` | Equity / total assets (%) |
| `SIZE` | log₂ total assets (one unit = a doubling of assets) |
| `NPL` | Non-performing loans / total loans (%) |
| `INF` | CPI inflation (%), annual |
| `GDP` | Real GDP growth (%), annual |
| `COVID` | 1 for 2020–2022, else 0 |
| `NPL_imputed` | 1 where the source table recorded 0 and the value was taken from financial statements (BVB 2018, VAB 2018, VAB 2019) |
| `COVID_source` | COVID flag as recorded in the source table (2019–2022), kept for comparison |

Sources: bank financial statements, World Bank Open Data, SSI price board.
