# Ontario Electricity Market & Battery Storage Analytics

**Author:** Aditya Sharma

## Project Overview

Independent energy market analytics and financial
modelling project using publicly available IESO
day-ahead Ontario electricity price data.

The project evaluates a hypothetical 10 MW / 40 MWh
battery energy storage system (BESS) through historical
dispatch optimization and investment feasibility analysis.

## Key Results

| Metric | Result |
|---|---:|
| Hourly electricity observations | 720 |
| Daily market reports | 30 |
| Baseline operating margin | CAD $30,865.14 |
| Optimized operating margin | CAD $41,309.77 |
| Incremental operating margin | CAD $10,444.63 |
| Illustrative capital investment | CAD $24,000,000.00 |
| Annualized operating cash flow | CAD $142,602.16 |
| Investment NPV | CAD $-22,779,399.84 |
| Additional annual net cash flow required | CAD $2,661,306.92 |
| Sensitivity combinations | 35 |

## Methodology

1. Automated IESO XML report collection.
2. Hourly price data extraction and quality validation.
3. Electricity price volatility and spread analysis.
4. Rule-based battery dispatch benchmarking.
5. Mixed-integer linear programming optimization.
6. Energy balance and operational constraint validation.
7. Fifteen-year discounted cash flow analysis.
8. Illustrative revenue-stacking scenarios.
9. Capital cost and revenue sensitivity analysis.

## Executive Dashboard

![Executive Dashboard](Ontario_BESS_Executive_Dashboard.png)

## Technical Tools

- Python
- Pandas and NumPy
- SciPy MILP optimization
- NumPy Financial
- Matplotlib and Seaborn
- XML data processing

## Data Source

Independent Electricity System Operator (IESO)

https://reports-public.ieso.ca/public/DAHourlyOntarioZonalPrice/

## Model Limitations

- Uses one month of historical day-ahead zonal prices.
- Annualized results are illustrations, not forecasts.
- Zonal prices are a proxy, not actual battery settlements.
- Battery specifications and investment costs are hypothetical.
- Additional revenue scenarios are illustrative and do not
  establish market eligibility or actual achievable revenue.
- Excludes taxes, financing, market fees and battery replacement.
- Historical optimization does not guarantee future performance.

This project is independent educational research and is
not affiliated with IESO or Rodan Energy.