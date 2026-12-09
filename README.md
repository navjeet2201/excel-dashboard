# Ambala Division (UMB) – Excel Dashboard Data

Formatted Excel workbooks for the operating dashboard.

```
├── Ambala_Dashboard_Data.xlsx   # all 19 sheets + clickable Index sheet
├── excel/                       # one formatted .xlsx per source file
└── data/                        # original CSV exports (unchanged)
```

## Formatting applied
- Arial font, navy header bands, banded rows, light borders, hidden gridlines
- Dates converted to real Excel dates (dd-mmm-yy); text numbers like `5,845.67` and `87.02%` converted to real numbers
- Negative variances shown in red; TOTAL rows highlighted
- Frozen header rows / DATE column and AutoFilter on the long daily sheets
- Tab colours: green = Freight, orange = Wagons & Engines, blue = Efficiency
- Cell positions are unchanged from the CSVs, so existing references keep working

## Data points worth checking (left as-is)
- `INTERCHANGE`: second table lists "Mar-25" where "Mar-24" is expected
- `Loco_Utilization`, `NTKM_PER_WAGON_DAY`, `WKM_PER_WAGON_DAY`: from the Nov row onward, the Var% value sits in a different column than in earlier rows
- `Rail_Co-efficient`: a few implausible values (e.g. 250736 for NFL/NLDM May-24, 0 production for 2023-24 Apr)
- `Earning`: Total row shows 0 for months with no data yet
