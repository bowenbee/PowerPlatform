# Calendar

![Calendar](assets/cmp_Calendar.png)

Modern month calendar with a month/year picker. Supports single, multi-date and range selection, week start on Sunday or Monday, and a Today button.

**Usage:** Outputs: DateOutput, MultiDateOutputs, StartRangeDate, EndRangeDate, RangeDateOutputs. Today is shown in bold but is only selected when the user taps it. In multi-date mode, tapping a selected date again removes it. The selected date stays selected when the user changes month or year. RangeDateOutputs is empty until both ends of the range are picked.

## Add it to your app

**YAML:** [`cmp_Calendar.pa.yaml`](cmp_Calendar.pa.yaml)

Component YAML can't be pasted straight onto a screen. Add it as a new component first:

1. Open the YAML file, select all, and copy it. On GitHub, the **Copy raw file** button does this in one click.
2. In Power Apps Studio, open **Tree view > Components** and choose **+ New component**.
3. Select the new component in the tree, then press **Ctrl+V**.
4. Rename it if you like, then add it to a screen from the **Insert** pane under **Library components** or **Components**.

All code is provided as-is under the repository's [MIT license](../../LICENSE). [Back to all components](../README.md)
