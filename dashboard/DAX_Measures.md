# Power BI DAX Measures

This document records the 13 measures used in the original Iswarya Fixed Asset Verification dashboard, transcribed from the Power BI formula screenshots. Measures are organized in the `Key Measures` table and reference the `Project Status` data table.

## Location progress (6 measures)

```dax
Total Locations =
DISTINCTCOUNT('Project Status'[Branch Code])

Locations Completed =
COALESCE(
    CALCULATE(
        DISTINCTCOUNT('Project Status'[Branch Code]),
        'Project Status'[PV Status] = "Done"
    ),
    0
)

Locations In Progress =
COALESCE(
    CALCULATE(
        DISTINCTCOUNT('Project Status'[Branch Code]),
        'Project Status'[PV Status] = "In Progress"
    ),
    0
)

Locations Pending =
COALESCE(
    CALCULATE(
        DISTINCTCOUNT('Project Status'[Branch Code]),
        ISBLANK('Project Status'[PV Status])
    ),
    0
)

Location Completion % =
DIVIDE(
    [Locations Completed],
    [Total Locations],
    0
)

Location Pending % =
DIVIDE(
    [Locations Pending],
    [Total Locations],
    0
)
```

**Logic:** Each location is counted by its distinct branch code. Completed locations have status `Done`, in-progress locations have status `In Progress`, and pending locations have blank PV status. COALESCE returns zero when a conditional count is blank. DIVIDE returns zero when the denominator is zero or blank. Format the two rate measures as percentages.

## Asset quantity (4 measures)

```dax
Total FAR Qty =
SUM('Project Status'[FAR Qty])

Total PV Qty =
SUM('Project Status'[Total PV Qty])

Total Shortage Qty =
VAR Result = SUM('Project Status'[Shortage Qty(FAR-Mapped)])
RETURN
IF(Result = 0, BLANK(), Result)

Total Excess Qty =
SUM('Project Status'[PV Excess Qty ])
```

**Logic:** The measures compare register quantities, total physical verification quantities, shortages and excess assets. The shortage measure returns BLANK when the sum is zero, avoiding unnecessary zero labels in visuals. The original excess quantity column name includes a trailing space, as shown in the formula screenshot.

## Asset value (3 measures)

```dax
FAR Value =
SUM('Project Status'[FAR Value(Mapped+Shortage)])

PV Value =
SUM('Project Status'[PV Value(Mapped)])

Shortage Value =
SUM('Project Status'[Shortage Value])
```

**Logic:** FAR Value is the recorded value of verifiable assets (mapped plus shortage). PV Value is the recorded value associated with mapped assets, not the value of all physically observed assets. Shortage Value is recorded asset value associated with unmatched FAR quantities, not a confirmed financial loss.

## Reproducing the measures

1. Import Sheet1 from the [branch-level Excel dataset](../dataset/Fixed_Asset_Summary.xlsx) into Power BI Desktop.
2. Name the imported table `Project Status`. Set quantities to whole numbers, value columns to decimal numbers and location identifiers/status to text.
3. Match column names exactly to the formulas. The published Excel workbook has the header `PV Excess Qty` without the trailing space present in the original Power BI formula. Either rename that imported column to `PV Excess Qty ` or adjust the measure reference to match your import.
4. Create the 13 measures individually. The `Key Measures` table is the original organizational table and is optional for reproduction.
5. Apply regional filters and branch code axes as appropriate.

The current published dataset reports all 26 locations as Done. The 86.17% mapping rate and 12.77% shortage value share in the project report are separate analytical ratios calculated from the latest Excel summary, not additional original dashboard DAX measures.

The formulas above were transcribed from screenshots; they were not independently executed in Power BI for this repository.

