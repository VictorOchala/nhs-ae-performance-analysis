# NHS A&E Performance Analysis | Excel

## Project overview

An interactive Excel dashboard analysing Accident & Emergency (A&E) demand, waiting time performance and emergency admissions across England during the 2025/26 financial year (April 2025 to March 2026).

The analysis covers 2,386 provider-month records across seven NHS regions and identifies monthly trends, regional differences and prolonged admission waits.

## Dashboard

![NHS A&E Performance Dashboard](Dashboard.png)

[Download the interactive Excel workbook](NHS_AE_Performance_Analysis.xlsx)

Open the workbook in desktop Microsoft Excel. Use the NHS Region slicer to filter the KPI cards and monthly charts. The two regional charts retain the all-region comparison.

## Key findings

- **27,976,025 A&E attendances** were recorded, including booked appointments.
- **74.93%** of attendances were completed within four hours, with 7,013,936 exceeding four hours.
- Monthly four-hour performance was lowest in January 2026 (72.45%) and highest in March 2026 (77.11%).
- London recorded the highest regional four-hour performance (77.23%), compared with 72.37% in the North West.
- The Midlands recorded the highest number of 12+ hour admission waits (146,681), out of 570,957 across England.
- There were 4,818,823 emergency admissions via A&E.

## Excel skills demonstrated

- Power Query: combined 12 monthly CSV files, cleaned and standardised the data, removed aggregate total rows and created calculated fields.
- PivotTables and Excel formulas: aggregated activity and calculated weighted four-hour performance rates.
- Data visualisation: designed KPI cards, line, column and horizontal bar charts.
- Interactive reporting: connected a regional slicer to the relevant PivotTables and tested single and multiple region selections.

## Data source and notes

Source: [NHS England, A&E Attendances and Emergency Admissions 2025/26](https://www.england.nhs.uk/statistics/statistical-work-areas/ae-waiting-times-and-activity/ae-attendances-and-emergency-admissions-2025-26/).

Four-hour performance is calculated as attendances within four hours divided by total attendances. Admission waits of 12+ hours are measured from the decision to admit, rather than arrival at A&E. Regional wait counts measure volume, not a rate adjusted for regional demand.

The published workbook contains the cleaned dataset and interactive analysis. External Power Query connections have been removed so that it can be used without the original CSV files. It represents a fixed historical reporting period.
