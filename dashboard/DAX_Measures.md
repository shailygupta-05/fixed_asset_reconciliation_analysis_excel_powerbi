# Reproducible Power BI DAX Measures

These examples reproduce the key metrics in the published branch-level workbook; they are not a recovered or tested export of the original PBIX measures.

## Setup

Import Sheet1 from [Fixed_Asset_Summary.xlsx](../dataset/Fixed_Asset_Summary.xlsx) in Power BI Desktop. Trim the column headers and name the table `AssetSummary`. Set branch codes and status to text, quantities to whole numbers and value fields to decimal numbers (INR). Create each measure separately. Format rate measures as percentages.

## Location progress

```dax
Total Locations = COALESCE(DISTINCTCOUNT('AssetSummary'[Branch Code]), 0)

Locations Completed = COALESCE(CALCULATE([Total Locations], 'AssetSummary'[PV Status] = "Done"), 0)

Locations In Progress = COALESCE(CALCULATE([Total Locations], 'AssetSummary'[PV Status] = "In Progress"), 0)

Locations Pending = COALESCE(CALCULATE([Total Locations], 'AssetSummary'[PV Status] = "Pending"), 0)

Location Completion % = DIVIDE([Locations Completed], [Total Locations])
```

The supplied snapshot contains only the status Done. For future records, verify the exact status labels and define how any blank or other statuses should be treated. These measures are intended for state and branch context, not for filtering by PV Status itself.

## Quantity measures

```dax
Total FAR Qty = SUM('AssetSummary'[FAR Qty])

Total PV Qty = SUM('AssetSummary'[Total PV Qty])

Mapped PV Qty = SUM('AssetSummary'[PV Mapped Qty])

Total Shortage Qty = SUM('AssetSummary'[Shortage Qty(FAR-Mapped)])

Total Excess Qty = SUM('AssetSummary'[PV Excess Qty])

FAR Mapping Rate = DIVIDE([Mapped PV Qty], [Total FAR Qty])

FAR Shortage Rate = DIVIDE([Total Shortage Qty], [Total FAR Qty])
```

## Recorded value measures

```dax
Verifiable FAR Value = SUM('AssetSummary'[FAR Value(Mapped+Shortage)])

Mapped PV Value = SUM('AssetSummary'[PV Value(Mapped)])

Total Shortage Value = SUM('AssetSummary'[Shortage Value])

Shortage Value % = DIVIDE([Total Shortage Value], [Verifiable FAR Value])
```

The value of total PV, including unmatched excess assets, is not available. Mapped PV value refers only to recorded value associated with matched assets.

## Reconciliation checks

```dax
FAR Qty Difference = [Total FAR Qty] - [Mapped PV Qty] - [Total Shortage Qty]

PV Qty Difference = [Total PV Qty] - [Mapped PV Qty] - [Total Excess Qty]

FAR Value Difference = ROUND([Verifiable FAR Value] - [Mapped PV Value] - [Total Shortage Value], 2)
```

Expected unfiltered results: 26 locations, 26 completed, zero in progress, zero pending, 100% location completion, FAR 1,005, PV 5,431, mapped 866, shortage 139, excess 4,565, mapping rate 86.17%, FAR value ₹60,249,191.99, mapped value ₹52,552,693.19, shortage value ₹7,696,498.80 (12.77%). All three reconciliation differences should be zero, within rounding tolerance.

## Visual setup

- Progress cards: four location-status measures.
- Gauge: Location Completion %; minimum 0, maximum 1, target 1.
- Consolidated column chart: Branch Code on X-axis, Total PV Qty on Y-axis. Add branch name, FAR quantity, mapped quantity, excess, shortage and values to Tooltips without repeating the plotted PV quantity.
- Regional quantity chart: FAR Qty, Total PV Qty, Shortage Qty and Excess Qty by Branch Code.
- Regional value chart: Verifiable FAR Value, Mapped PV Value and Total Shortage Value by Branch Code.
- Regional page filters: Karnataka; Maharashtra; Telangana; West Bengal and Uttar Pradesh.

