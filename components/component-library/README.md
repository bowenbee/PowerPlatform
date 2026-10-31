# Component Library (copy-paste YAML)

Canvas app components written in Power Fx, shared as YAML so you can copy one into your own app without importing a whole component library.

Some of these also have their own folder under [`components`](../) with a write-up and a downloadable `.msapp`. Where one exists it is linked below. The YAML in this folder is the most current version, so if the two ever differ, use the YAML.

## How to use a component

Component YAML can't be pasted straight onto a screen. Add it as a new component first:

1. Open the YAML file below, select all, and copy it.
2. In Power Apps Studio, open **Tree view > Components** and choose **+ New component**.
3. Select the new component in the tree, then press **Ctrl+V**.
4. Rename it if you like, then add it to a screen from the **Insert** pane under **Library components** or **Components**.

Each component's custom properties (inputs, outputs and events) are listed in its description below.

## Navigation and layout

### Header

![Header](assets/cmp_Header_v2.png)

Page header bar with a gradient background, logo, current user name and photo, title and optional home icon. Switches between full and compact layouts.

**Usage:** Logo and LogoIcon default to a blank image in this copy. Set them to your own logo images. Set Title, Theme colors and handle the home icon with OnSelectedIcon.

**YAML:** [`cmp_Header_v2.pa.yaml`](yaml/cmp_Header_v2.pa.yaml)

### Menu

![Menu](assets/cmp_MenuComponent.png)

Modern pill-style menu with a soft selected state and rounded accent bar. Configurable item height, font size and colors.

**Usage:** Bind NavItems to your menu items.

**YAML:** [`cmp_MenuComponent.pa.yaml`](yaml/cmp_MenuComponent.pa.yaml)

### Mobile Navigation Bar

![Mobile Navigation Bar](assets/cmp_MobileNavBar.png)

Floating pill-shaped bottom navigation bar for mobile layouts, with SVG icons, an active indicator and a SelectedItem output.

**Usage:** Set NavItems (ID, Title, IconSvg inner markup) and handle taps with OnItemSelect.

**YAML:** [`cmp_MobileNavBar.pa.yaml`](yaml/cmp_MobileNavBar.pa.yaml)

### Fluent 2 Nav Pane

![Fluent 2 Nav Pane](assets/Fluent2NavPane.png)

Fluent 2 style left navigation pane as a component, with the current screen highlighted from App.ActiveScreen.

**Usage:** Bind NavItems; each item carries the screen it navigates to.

**YAML:** [`Fluent2NavPane.pa.yaml`](yaml/Fluent2NavPane.pa.yaml) · [Write-up and `.msapp` download](../Fluent2%20Toolbar%20Compact%20Nav/)

## Pickers and inputs

### Alphabet Picker

![Alphabet Picker](assets/cmp_AlphaGalleryVertical_v2.png)

A-Z letter picker with 'All' and '#' entries. Vertical or horizontal layout, optional banded rows, and a SelectedLetter output.

**Usage:** Read SelectedLetter to filter your data. Set OrientationIsVertical to switch layout.

**YAML:** [`cmp_AlphaGalleryVertical_v2.pa.yaml`](yaml/cmp_AlphaGalleryVertical_v2.pa.yaml) · [Write-up and `.msapp` download](../Alphabet%20Selector/)

### Calendar

![Calendar](assets/cmp_Calendar.png)

Modern month calendar with a month/year picker. Supports single, multi-date and range selection, week start on Sunday or Monday, and a Today button.

**Usage:** Outputs: DateOutput, MultiDateOutputs, StartRangeDate, EndRangeDate, RangeDateOutputs. Today is shown in bold but is only selected when the user taps it.

**YAML:** [`cmp_Calendar.pa.yaml`](yaml/cmp_Calendar.pa.yaml)

### Week Of Picker - Modern

![Week Of Picker - Modern](assets/cmp_Date_WeekOf_Modern.png)

Modern week picker with prior/next week navigation, configurable week start day and date format. Never allows an empty selection.

**Usage:** Read DateOutputs for the selected week.

**YAML:** [`cmp_Date_WeekOf_Modern.pa.yaml`](yaml/cmp_Date_WeekOf_Modern.pa.yaml) · [Write-up and `.msapp` download](../WeekOfSelector/)

### Week Of Picker - Classic

![Week Of Picker - Classic](assets/cmp_DateWeekOf_Classic.png)

Week-of picker built from classic controls: previous and next arrows, a week dropdown and a Reset link. Outputs the selected week as a record.

**Usage:** Read DateOutput (WeekStart, WeekEnd, Title and more). Handle PreviousOnSelect, NextOnSelect and ResetOnSelect to move WeekCounter; set WeekStart, DateFormat and Theme to suit. For modern styling use Week Of Picker - Modern.

**YAML:** [`cmp_DateWeekOf_Classic.pa.yaml`](yaml/cmp_DateWeekOf_Classic.pa.yaml) · [Write-up and `.msapp` download](../WeekOfSelector/)

### Year, Month, Week Picker

![Year, Month, Week Picker](assets/cmp_Date_Year_Month_WeekOf.png)

Three cascading dropdowns (Year, Month, Week) to pick a week. Always has a selection, defaulting to the current week, and outputs the dates in the chosen week.

**Usage:** Read SelectWeekOfDates for the days in the chosen week. Set StartingYear, EndingYear, DefaultYear, DefaultMonth and WeekStartDay. WeekTable lists every week in the chosen month.

**YAML:** [`cmp_Date_Year_Month_WeekOf.pa.yaml`](yaml/cmp_Date_Year_Month_WeekOf.pa.yaml) · [Write-up and `.msapp` download](../YearMonthWeekOf/)

### Sortable Gallery Header

![Sortable Gallery Header](assets/cmp_SortGalHeader.png)

Clickable column header row for galleries, with sort direction icons. Outputs SelectedItem and SortOrder to drive SortByColumns.

**Usage:** Set Items to your column list and use SelectedItem and SortOrder in your gallery's Items formula.

**YAML:** [`cmp_SortGalHeader.pa.yaml`](yaml/cmp_SortGalHeader.pa.yaml)

### Primary Button

![Primary Button](assets/cmp_Button_Primary.png)

Gradient primary button with light/dark mode, configurable text, colors, corner radius and tooltip.

**Usage:** Handle clicks with the OnSelect event.

**YAML:** [`cmp_Button_Primary.pa.yaml`](yaml/cmp_Button_Primary.pa.yaml)

### Secondary Button

![Secondary Button](assets/cmp_Button_Secondary.png)

Secondary button with a transparent center and a gradient outline ring. Light/dark mode, configurable text, colors, radius and tooltip.

**Usage:** Handle clicks with the OnSelect event.

**YAML:** [`cmp_Button_Secondary.pa.yaml`](yaml/cmp_Button_Secondary.pa.yaml)

## Status and feedback

### Message Banner

![Message Banner](assets/cmp_MessageBanner.png)

Full-width banner for warning, error, success and info messages, each with its own icon and colors.

**Usage:** Set SelectedID to choose Warning (1), Error (2), Success (3) or Info (4).

**YAML:** [`cmp_MessageBanner.pa.yaml`](yaml/cmp_MessageBanner.pa.yaml) · [Write-up and `.msapp` download](../MessageBanner/)

### No Data Screen

![No Data Screen](assets/cmp_NoData.png)

Full-screen empty state with an icon and a message for when there is nothing to display.

**Usage:** Full-screen empty state. Set NoDataText, NoDataFontSize and IconColor.

**YAML:** [`cmp_NoData.pa.yaml`](yaml/cmp_NoData.pa.yaml)

### Horizontal Progress Timeline - Modern

![Horizontal Progress Timeline - Modern](assets/cmp_HorizontalProgressTimeline_Modern.png)

Horizontal stage timeline in the style of a Business Process Flow, with completed, active and upcoming states.

**Usage:** Bind TableData to your stages and set ActiveStage.

**YAML:** [`cmp_HorizontalProgressTimeline_Modern.pa.yaml`](yaml/cmp_HorizontalProgressTimeline_Modern.pa.yaml) · [Write-up and `.msapp` download](../Progress%20Timeline/)

### Vertical Progress Timeline - Modern

![Vertical Progress Timeline - Modern](assets/cmp_VerticalProgressTimeline_Modern.png)

Vertical stage timeline with completed, active and upcoming states and optional descending order.

**Usage:** Bind TableData to your stages, set ActiveStage, and use SortDescending to reverse the order.

**YAML:** [`cmp_VerticalProgressTimeline_Modern.pa.yaml`](yaml/cmp_VerticalProgressTimeline_Modern.pa.yaml) · [Write-up and `.msapp` download](../Progress%20Timeline/)

### Greeting

![Greeting](assets/cmp_Greeting.png)

Time-of-day greeting (Good Morning, Afternoon or Evening) with a matching icon and gradient text, addressed to the current user's first name.

**Usage:** Set GreetingName to override the name, FontSize for size, and Colors or TimeOfDay to override the automatic values.

**YAML:** [`cmp_Greeting.pa.yaml`](yaml/cmp_Greeting.pa.yaml)

## KPIs and cards

### KPI Cards

![KPI Cards](assets/cmp_KPI_Gallery_Cards.png)

Responsive gallery of KPI cards with a gradient value, title and optional icon on a soft shadowed background. Up to 4 cards per row depending on width.

**Usage:** Bind KPIItems (ID, Title, Value, Icon). Use CardTemplateHeight, ShowIcon, TitleFontSize, ValueFontSize and ColorTheme to style it. Width and Height default to the app size; resize the component as needed. Display only: it has no select event.

**YAML:** [`cmp_KPI_Gallery_Cards.pa.yaml`](yaml/cmp_KPI_Gallery_Cards.pa.yaml) · [Write-up and `.msapp` download](../KPI%20Responsive%20Gallery%20Cards/)

### KPI Action Card

![KPI Action Card](assets/cmp_CardKPITile.png)

Modern clickable card with a tinted icon badge, a small label and a large number. Can run an action when tapped.

**Usage:** Set TextDescription, Counter and SVGIcon; use PrimaryColor, TileColor, TitleColor and DescriptionColor to style it. Clickable is on by default; handle taps with OnTileSelect (its default shows a demo Notify message, so replace it).

**YAML:** [`cmp_CardKPITile.pa.yaml`](yaml/cmp_CardKPITile.pa.yaml)

## Notes

- The Header component's logo and icon default to a blank image here, because a pasted copy has no media resource to point at. Set them to your own images.
- Several components use modern controls and Power Fx features that need a recent version of Power Apps Studio.
- All code is provided as-is under the repository's [MIT license](../../LICENSE).
