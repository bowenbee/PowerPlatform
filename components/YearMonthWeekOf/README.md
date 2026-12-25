# Overview

The **Year Month Week Of** component is built using **Power Fx** and allows users to filter time-based data by **year**, **month**, and **week of**.  
All date calculations are performed dynamically based on the custom properties selected.

![Image1](assets/YearMonthWeekof1.png)

The outputs of the component generate a Table of dates within the Week of range which then can be used for filtering against other data sources.

![Image1](assets/YearMonthWeekof2.png)

---

# Custom Properties

- **Starting Year**  
  Specifies the starting year for filtering.

- **Ending Year**  
  Specifies the ending year for filtering.

- **Default Year**  
  Defaults to the current year (used for the Year dropdown).

- **Default Month**  
  Defaults to the current month (used for the Month dropdown).

- **Week Start Day**  
  Specifies the starting day of the week (default: Monday).

## Copy-Paste YAML

Component YAML can't be pasted straight onto a screen. In Power Apps Studio, open **Tree view > Components**, choose **+ New component**, select it, then press **Ctrl+V** with the YAML copied. See [all components](../README.md) for more detail:

- [Year, Month, Week Picker](cmp_Date_Year_Month_WeekOf.pa.yaml)
