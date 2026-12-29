# HomeTech Solutions: Rental Energy and Maintenance Analytics

An energy and maintenance analytics engagement across 170 rental units in 2024, built to find where energy use and HVAC failures concentrate and what can defensibly be done about them. The central discipline of the project is unit honesty: the energy units and reading intervals are unconfirmed, so results are reported in source units with screened scenarios, not as verified kWh or currency savings.

## Business problem

Property management needed visibility into energy use by occupancy, HVAC settings during vacancy, and repeat maintenance failures across the portfolio. The risk was ranking units or claiming savings from raw means distorted by outliers, missing readings, and unconfirmed measurement units.

## Data and grain

- **Period:** 2024 readings
- **Portfolio:** 170 rental units
- **Sensor data:** 4,050 rows deduplicated to 4,000 readings
- **Maintenance data:** 345 events across 169 units

Sensor and maintenance data were aggregated separately by unit before joining, to avoid many-to-many inflation. Readings are sparse and irregular (median unit gap 9.73 days), so totals describe recorded samples, not continuous consumption.

## Tools

- **Excel:** formula-driven dashboard workbook with native charts and filters
- **PivotTables:** occupancy, HVAC setting, and maintenance breakdowns
- **Python:** deduplication, outlier screening, and scenario calculation

## Method and definitions

- Deduplicated sensor rows (4,050 → 4,000) and separated valid from missing energy readings before any totals.
- Screened IQR outliers rather than deleting them, reporting raw and screened means side by side.
- Compared occupied versus vacant readings, and flagged high HVAC settings during vacancy as a screening rule, not a comfort standard.
- Counted maintenance events by type and repeat failures by unit; the resolution field describes actions taken, not confirmed resolution.
- Built a base-case scenario on screened addressable energy only, with the avoidable share stated as an assumption.

## Key findings

| Measure | Result | Denominator / definition |
| --- | ---: | --- |
| Valid energy readings | 3,600 of 4,000 (90%) | After deduplication |
| Observed energy sum | 77,045.26 source units | Units/intervals unconfirmed; not verified kWh |
| Mean per valid reading | 21.40 raw; 17.99 screened | Screened excludes 7 IQR outliers |
| Outlier concentration | 7 readings = 16.11% of observed sum | Across 6 units |
| Occupied vs vacant mean | 27.85 vs 15.35 | Per valid reading |
| Vacant share of observed energy | 37.03% | Vacant readings' share of observed sum |
| Vacancy high HVAC setting | 306 of 2,073 (14.76%) | Vacancy readings with high setting |
| Vacancy appliance use | 24.65% | Vacancy readings with appliance flag |
| HVAC failures | 153 of 345 events (44.35%) | Maintenance events; 40 units had 2+ HVAC failures |
| Base scenario | 654.01 source units (1.01% of screened baseline) | 10% of 6,540.10 addressable screened energy |

- Outliers dominate raw totals: seven readings across six units account for 16.11% of the observed sum, so unit efficiency rankings on raw means would be misleading. Screened figures are the reporting basis.
- Vacant units still account for 37.03% of observed energy, with a vacant mean of 15.35 against 27.85 occupied. During vacancy, 14.76% of readings show a high HVAC setting and 24.65% show appliance use, the clearest operational review queue.
- HVAC failures are the largest maintenance category at 153 of 345 events (44.35%), and 40 units had two or more HVAC failures, pointing to repeat-failure units rather than isolated incidents. No downtime or cost data was supplied.
- The base scenario is deliberately modest: avoiding 10% of the 6,540.10 addressable screened source units equals 654.01, or 1.01% of the screened baseline. Without confirmed units and tariffs, no currency savings, ROI, or payback can be stated.
- HVAC setting is a level (0–5), not runtime or setpoint; its strong association with energy (Spearman 0.976) is not proof that changing settings alone causes proportional savings.

## Dashboard

![HomeTech dashboard view 1, energy overview](HomeTech_View_1_Updated.png)

![HomeTech dashboard view 2, occupancy and HVAC](HomeTech_View_2_Updated.png)

![HomeTech dashboard view 3, maintenance](HomeTech_View_3_Updated.png)

![HomeTech dashboard view 4, comfort and scenario](HomeTech_View_4_Updated.png)

The Excel dashboard reports valid readings, observed and screened energy in source units, and monthly recorded samples, with the unconfirmed-units caveat on the page.

## Recommendations

1. **Confirm measurement first:** verify energy units, reading intervals, and sensor coverage before any savings target or tenant communication.
2. **Review vacancy settings:** work the 306 high-setting vacancy readings as an operations queue, checking schedules and defaults unit by unit.
3. **Target repeat HVAC failures:** prioritise the 40 units with two or more HVAC failures for root-cause inspection rather than repeat callouts.
4. **Pilot before scaling:** trial vacancy setback defaults on a unit subset with a comparison group, measuring screened energy and comfort guardrails.

## Limitations and what was not claimed

- Energy is reported in source units; units and intervals are unconfirmed, so no verified kWh, currency savings, ROI, or payback is claimed.
- Readings are sparse and irregular; monthly totals describe recorded samples only, and forecasting was deferred.
- Comfort thresholds are illustrative analyst screening rules, not agreed standards; preference fields are reading counts, not tenant complaints.
- Associations (including the setting–energy correlation) are not causal effects.
- Maintenance resolution text describes actions, not confirmed resolution; no downtime or cost claims are made.

## Definitions used

| Term | Definition in this project |
| --- | --- |
| Valid reading | Deduplicated sensor row with a usable energy value |
| Source units | Energy as supplied; unit and interval unconfirmed |
| Screened energy | Observed energy excluding flagged IQR outliers |
| Vacancy high setting | Vacant reading with HVAC setting in the high band |
| Addressable energy | Screened vacancy high-setting energy in the scenario |

## Data-quality checks

- Deduplication audit: 4,050 sensor rows reduced to 4,000, with 3,600 valid energy readings.
- Outlier screen reported, not silently deleted: 7 readings, 16.11% of observed sum.
- Separate aggregation by unit before joining sensor and maintenance data.
- Occupancy and vacancy denominators stated for every rate.
- Scenario assumptions separated from measured results.

## Deliverables

- Excel dashboard workbook with energy overview, HVAC/vacancy, comfort, and maintenance views.
- Python analysis for deduplication, screening, and scenarios.
- Business insights report with methods, findings, and limitations.

## How to read these results

Read every energy figure as recorded source units under unconfirmed measurement, and screened figures as the decision basis. The value of the project is the review queues it produces, vacancy settings and repeat HVAC failures, plus a scenario sized honestly at about 1% of the screened baseline.

## About the analyst

Jerry Olatoyan is a Calgary-based Data Analyst working in business intelligence, data quality, and CRM data operations.

- Portfolio: https://muse.ai/s/portfolio-site-draft-xyy6xsxt8xqsxwxdxe/JoCuYwDDkEH7FG0NFGWdayDLFXtpympDScpN1r6nqTI
- LinkedIn: https://www.linkedin.com/in/jerry-olatoyan/
