<h1 align="center">Power Apps Components</h1>

<p align="center">
  <a href="#every-component-at-a-glance"><img src="https://img.shields.io/badge/components-19-5B21B6?style=flat-square" alt="19 components"></a>
  <a href="#snippets"><img src="https://img.shields.io/badge/snippets-5-0E7490?style=flat-square" alt="5 snippets"></a>
  <a href="../LICENSE"><img src="https://img.shields.io/badge/license-MIT-4D7C0F?style=flat-square" alt="MIT license"></a>
  <img src="https://img.shields.io/badge/format-copy--paste_YAML-C2410C?style=flat-square" alt="Copy-paste YAML">
  <img src="https://img.shields.io/badge/built_with-Power_Fx-334155?style=flat-square" alt="Built with Power Fx">
</p>

<p align="center">
  <a href="#browse-by-category"><strong>Browse by category</strong></a>&nbsp;·&nbsp;
  <a href="#use-one-in-four-steps">Use one in four steps</a>&nbsp;·&nbsp;
  <a href="#every-component-at-a-glance">Every component at a glance</a>
</p>

Canvas app components written in Power Fx. Each one has its own folder with a README, a screenshot and the component as copy-paste YAML, so you can add it to your own app without importing a whole component library.

Further down, [snippets](#snippets) are ready-made controls (galleries, navigation, screen layouts) rather than components. They paste straight onto a screen.

> [!TIP]
> Some folders also have a downloadable `.msapp` from an older write-up. The YAML is the most current version, so if the two ever differ, use the YAML.

## Use one in four steps

Component YAML can't be pasted straight onto a screen. Add it as a new component first:

1. Open the YAML file, select all, and copy it. On GitHub, the **Copy raw file** button does this in one click.
2. In Power Apps Studio, open **Tree view > Components** and choose **+ New component**.
3. Select the new component in the tree, then press **Ctrl+V**.
4. Rename it if you like, then add it to a screen from the **Insert** pane under **Library components** or **Components**.

## Browse by category

[Navigation and layout](#navigation-and-layout) · [Pickers and inputs](#pickers-and-inputs) · [Status and feedback](#status-and-feedback) · [KPIs and cards](#kpis-and-cards) · [Snippets](#snippets)

### Navigation and layout

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="Page%20Header/"><img src="Page%20Header/assets/cmp_Header_v2_card.png" alt="Screenshot of the Page Header component" width="100%"></a>
      <h3><a href="Page%20Header/">Page Header</a></h3>
      <p>Page header bar with a gradient background, logo, current user name and photo, title and optional home icon. Switches between full and compact layouts.</p>
      <p><sub><strong>Usage:</strong> Logo and LogoIcon default to a blank image in this copy. Set them to your own logo images. Set Title, Theme colors and handle the home icon with OnSelectedIcon.</sub></p>
      <p><a href="Page%20Header/cmp_Header_v2.pa.yaml"><strong>YAML</strong></a> · <a href="Page%20Header/">Paste steps</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="Menu/"><img src="Menu/assets/cmp_MenuComponent_card.png" alt="Screenshot of the Menu component" width="100%"></a>
      <h3><a href="Menu/">Menu</a></h3>
      <p>Modern pill-style menu with a soft selected state and rounded accent bar. Configurable item height, font size and colors.</p>
      <p><sub><strong>Usage:</strong> Bind NavItems to your menu items.</sub></p>
      <p><a href="Menu/cmp_MenuComponent.pa.yaml"><strong>YAML</strong></a> · <a href="Menu/">Paste steps</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="Mobile%20Nav%20Bar/"><img src="Mobile%20Nav%20Bar/assets/cmp_MobileNavBar_card.png" alt="Screenshot of the Mobile Navigation Bar component" width="100%"></a>
      <h3><a href="Mobile%20Nav%20Bar/">Mobile Navigation Bar</a></h3>
      <p>Floating pill-shaped bottom navigation bar for mobile layouts, with SVG icons, an active indicator and a SelectedItem output.</p>
      <p><sub><strong>Usage:</strong> Set NavItems (ID, Title, IconSvg inner markup) and handle taps with OnItemSelect. On each screen, set DefaultSelectedID to that screen's item.</sub></p>
      <p><a href="Mobile%20Nav%20Bar/cmp_MobileNavBar.pa.yaml"><strong>YAML</strong></a> · <a href="Mobile%20Nav%20Bar/">Paste steps</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="Fluent2%20Toolbar%20Compact%20Nav/"><img src="Fluent2%20Toolbar%20Compact%20Nav/assets/Fluent2NavPane_card.png" alt="Screenshot of the Fluent 2 Nav Pane component" width="100%"></a>
      <h3><a href="Fluent2%20Toolbar%20Compact%20Nav/">Fluent 2 Nav Pane</a></h3>
      <p>Fluent 2 style left navigation pane as a component, with the current screen highlighted from App.ActiveScreen.</p>
      <p><sub><strong>Usage:</strong> Bind NavItems; each item carries the screen it navigates to.</sub></p>
      <p><a href="Fluent2%20Toolbar%20Compact%20Nav/Fluent2NavPane.pa.yaml"><strong>YAML</strong></a> · <a href="Fluent2%20Toolbar%20Compact%20Nav/">Paste steps</a> · <a href="Fluent2%20Toolbar%20Compact%20Nav/"><code>.msapp</code> download</a></p>
    </td>
  </tr>
</table>

### Pickers and inputs

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="Alphabet%20Selector/"><img src="Alphabet%20Selector/assets/cmp_AlphaGalleryVertical_v2_card.png" alt="Screenshot of the Alphabet Picker component" width="100%"></a>
      <h3><a href="Alphabet%20Selector/">Alphabet Picker</a></h3>
      <p>A-Z letter picker with 'All' and '#' entries. Vertical or horizontal layout, optional banded rows, and a SelectedLetter output.</p>
      <p><sub><strong>Usage:</strong> Read SelectedLetter to filter your data. Set OrientationIsVertical to switch layout.</sub></p>
      <p><a href="Alphabet%20Selector/cmp_AlphaGalleryVertical_v2.pa.yaml"><strong>YAML</strong></a> · <a href="Alphabet%20Selector/">Paste steps</a> · <a href="Alphabet%20Selector/"><code>.msapp</code> download</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="Calendar/"><img src="Calendar/assets/cmp_Calendar_card.png" alt="Screenshot of the Calendar component" width="100%"></a>
      <h3><a href="Calendar/">Calendar</a></h3>
      <p>Modern month calendar with a month/year picker. Supports single, multi-date and range selection, week start on Sunday or Monday, and a Today button.</p>
      <p><sub><strong>Usage:</strong> Outputs: DateOutput, MultiDateOutputs, StartRangeDate, EndRangeDate, RangeDateOutputs. Today is shown in bold but is only selected when the user taps it. In multi-date mode, tap a date again to remove it.</sub></p>
      <p><a href="Calendar/cmp_Calendar.pa.yaml"><strong>YAML</strong></a> · <a href="Calendar/">Paste steps</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="WeekOfSelector/"><img src="WeekOfSelector/assets/cmp_Date_WeekOf_Modern_card.png" alt="Screenshot of the Week Of Picker - Modern component" width="100%"></a>
      <h3><a href="WeekOfSelector/">Week Of Picker - Modern</a></h3>
      <p>Modern week picker with prior/next week navigation, configurable week start day and date format. Never allows an empty selection.</p>
      <p><sub><strong>Usage:</strong> Read DateOutputs for the selected week.</sub></p>
      <p><a href="WeekOfSelector/cmp_Date_WeekOf_Modern.pa.yaml"><strong>YAML</strong></a> · <a href="WeekOfSelector/">Paste steps</a> · <a href="WeekOfSelector/"><code>.msapp</code> download</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="WeekOfSelector/"><img src="WeekOfSelector/assets/cmp_DateWeekOf_Classic_card.png" alt="Screenshot of the Week Of Picker - Classic component" width="100%"></a>
      <h3><a href="WeekOfSelector/">Week Of Picker - Classic</a></h3>
      <p>Week-of picker built from classic controls: previous and next arrows, a week dropdown and a Reset link. Outputs the selected week as a record.</p>
      <p><sub><strong>Usage:</strong> Read DateOutput (WeekStart, WeekEnd, Title and more). The arrows, dropdown and Reset work on their own; WeekCounter optionally sets the starting week, in days. Set WeekStart, DateFormat and Theme to suit. For modern styling use Week Of Picker - Modern.</sub></p>
      <p><a href="WeekOfSelector/cmp_DateWeekOf_Classic.pa.yaml"><strong>YAML</strong></a> · <a href="WeekOfSelector/">Paste steps</a> · <a href="WeekOfSelector/"><code>.msapp</code> download</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="YearMonthWeekOf/"><img src="YearMonthWeekOf/assets/cmp_Date_Year_Month_WeekOf_card.png" alt="Screenshot of the Year, Month, Week Picker component" width="100%"></a>
      <h3><a href="YearMonthWeekOf/">Year, Month, Week Picker</a></h3>
      <p>Three cascading dropdowns (Year, Month, Week) to pick a week. Always has a selection, defaulting to the current week, and outputs the dates in the chosen week.</p>
      <p><sub><strong>Usage:</strong> Read SelectWeekOfDates for the days in the chosen week. Set StartingYear, EndingYear, DefaultYear, DefaultMonth and WeekStartDay. WeekTable lists every week in the chosen month.</sub></p>
      <p><a href="YearMonthWeekOf/cmp_Date_Year_Month_WeekOf.pa.yaml"><strong>YAML</strong></a> · <a href="YearMonthWeekOf/">Paste steps</a> · <a href="YearMonthWeekOf/"><code>.msapp</code> download</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="Sortable%20Gallery%20Header/"><img src="Sortable%20Gallery%20Header/assets/cmp_SortGalHeader_card.png" alt="Screenshot of the Sortable Gallery Header component" width="100%"></a>
      <h3><a href="Sortable%20Gallery%20Header/">Sortable Gallery Header</a></h3>
      <p>Clickable column header row for galleries, with sort direction icons. Outputs SelectedItem and SortOrder to drive SortByColumns.</p>
      <p><sub><strong>Usage:</strong> Set Items to your column list and use SelectedItem and SortOrder in your gallery's Items formula.</sub></p>
      <p><a href="Sortable%20Gallery%20Header/cmp_SortGalHeader.pa.yaml"><strong>YAML</strong></a> · <a href="Sortable%20Gallery%20Header/">Paste steps</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="Primary%20Button/"><img src="Primary%20Button/assets/cmp_Button_Primary_card.png" alt="Screenshot of the Primary Button component" width="100%"></a>
      <h3><a href="Primary%20Button/">Primary Button</a></h3>
      <p>Gradient primary button with light/dark mode, configurable text, colors, corner radius and tooltip.</p>
      <p><sub><strong>Usage:</strong> Handle clicks with the OnSelect event.</sub></p>
      <p><a href="Primary%20Button/cmp_Button_Primary.pa.yaml"><strong>YAML</strong></a> · <a href="Primary%20Button/">Paste steps</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="Secondary%20Button/"><img src="Secondary%20Button/assets/cmp_Button_Secondary_card.png" alt="Screenshot of the Secondary Button component" width="100%"></a>
      <h3><a href="Secondary%20Button/">Secondary Button</a></h3>
      <p>Secondary button with a transparent center and a gradient outline ring. Light/dark mode, configurable text, colors, radius and tooltip.</p>
      <p><sub><strong>Usage:</strong> Handle clicks with the OnSelect event.</sub></p>
      <p><a href="Secondary%20Button/cmp_Button_Secondary.pa.yaml"><strong>YAML</strong></a> · <a href="Secondary%20Button/">Paste steps</a></p>
    </td>
  </tr>
</table>

### Status and feedback

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="MessageBanner/"><img src="MessageBanner/assets/cmp_MessageBanner_card.png" alt="Screenshot of the Message Banner component" width="100%"></a>
      <h3><a href="MessageBanner/">Message Banner</a></h3>
      <p>Full-width banner for warning, error, success and info messages, each with its own icon and colors.</p>
      <p><sub><strong>Usage:</strong> Set SelectedID to choose Warning (1), Error (2), Success (3) or Info (4).</sub></p>
      <p><a href="MessageBanner/cmp_MessageBanner.pa.yaml"><strong>YAML</strong></a> · <a href="MessageBanner/">Paste steps</a> · <a href="MessageBanner/"><code>.msapp</code> download</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="No%20Data%20Screen/"><img src="No%20Data%20Screen/assets/cmp_NoData_card.png" alt="Screenshot of the No Data Screen component" width="100%"></a>
      <h3><a href="No%20Data%20Screen/">No Data Screen</a></h3>
      <p>Full-screen empty state with an icon and a message for when there is nothing to display.</p>
      <p><sub><strong>Usage:</strong> Full-screen empty state. Set NoDataText, NoDataFontSize and IconColor.</sub></p>
      <p><a href="No%20Data%20Screen/cmp_NoData.pa.yaml"><strong>YAML</strong></a> · <a href="No%20Data%20Screen/">Paste steps</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="Progress%20Timeline/"><img src="Progress%20Timeline/assets/cmp_HorizontalProgressTimeline_Modern_card.png" alt="Screenshot of the Horizontal Progress Timeline - Modern component" width="100%"></a>
      <h3><a href="Progress%20Timeline/">Horizontal Progress Timeline - Modern</a></h3>
      <p>Horizontal stage timeline in the style of a Business Process Flow, with completed, active and upcoming states.</p>
      <p><sub><strong>Usage:</strong> Bind TableData to your stages and set ActiveStage.</sub></p>
      <p><a href="Progress%20Timeline/cmp_HorizontalProgressTimeline_Modern.pa.yaml"><strong>YAML</strong></a> · <a href="Progress%20Timeline/">Paste steps</a> · <a href="Progress%20Timeline/"><code>.msapp</code> download</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="Progress%20Timeline/"><img src="Progress%20Timeline/assets/cmp_VerticalProgressTimeline_Modern_card.png" alt="Screenshot of the Vertical Progress Timeline - Modern component" width="100%"></a>
      <h3><a href="Progress%20Timeline/">Vertical Progress Timeline - Modern</a></h3>
      <p>Vertical stage timeline with completed, active and upcoming states and optional descending order.</p>
      <p><sub><strong>Usage:</strong> Bind TableData to your stages, set ActiveStage, and use SortDescending to reverse the order.</sub></p>
      <p><a href="Progress%20Timeline/cmp_VerticalProgressTimeline_Modern.pa.yaml"><strong>YAML</strong></a> · <a href="Progress%20Timeline/">Paste steps</a> · <a href="Progress%20Timeline/"><code>.msapp</code> download</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="Greeting/"><img src="Greeting/assets/cmp_Greeting_card.png" alt="Screenshot of the Greeting component" width="100%"></a>
      <h3><a href="Greeting/">Greeting</a></h3>
      <p>Time-of-day greeting (Good Morning, Afternoon or Evening) with a matching icon and gradient text, addressed to the current user's first name.</p>
      <p><sub><strong>Usage:</strong> Set GreetingName to override the name, FontSize for size, and Colors or TimeOfDay to override the automatic values.</sub></p>
      <p><a href="Greeting/cmp_Greeting.pa.yaml"><strong>YAML</strong></a> · <a href="Greeting/">Paste steps</a></p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="Fluent2PopUp/">Fluent 2 Pop-up</a></h3>
      <p>Pop-up dialog styled on Fluent 2 design principles. Available as a <code>.msapp</code> download only for now.</p>
      <p><a href="Fluent2PopUp/"><code>.msapp</code> download</a></p>
    </td>
  </tr>
</table>

### KPIs and cards

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="KPI%20Responsive%20Gallery%20Cards/"><img src="KPI%20Responsive%20Gallery%20Cards/assets/cmp_KPI_Gallery_Cards_card.png" alt="Screenshot of the KPI Cards component" width="100%"></a>
      <h3><a href="KPI%20Responsive%20Gallery%20Cards/">KPI Cards</a></h3>
      <p>Responsive gallery of KPI cards with a gradient value, title and optional icon on a soft shadowed background. Up to 4 cards per row depending on width.</p>
      <p><sub><strong>Usage:</strong> Bind KPIItems (ID, Title, Value, Icon). Use CardTemplateHeight, ShowIcon, TitleFontSize, ValueFontSize and ColorTheme to style it. Width and Height default to the app size; resize the component as needed. Display only: it has no select event.</sub></p>
      <p><a href="KPI%20Responsive%20Gallery%20Cards/cmp_KPI_Gallery_Cards.pa.yaml"><strong>YAML</strong></a> · <a href="KPI%20Responsive%20Gallery%20Cards/">Paste steps</a> · <a href="KPI%20Responsive%20Gallery%20Cards/"><code>.msapp</code> download</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="KPI%20Action%20Card/"><img src="KPI%20Action%20Card/assets/cmp_CardKPITile_card.png" alt="Screenshot of the KPI Action Card component" width="100%"></a>
      <h3><a href="KPI%20Action%20Card/">KPI Action Card</a></h3>
      <p>Modern clickable card with a tinted icon badge, a small label and a large number. Can run an action when tapped.</p>
      <p><sub><strong>Usage:</strong> Set TextDescription, Counter and SVGIcon; use PrimaryColor, TileColor, TitleColor and DescriptionColor to style it. Clickable is on by default; handle taps with OnTileSelect (its default shows a demo Notify message, so replace it).</sub></p>
      <p><a href="KPI%20Action%20Card/cmp_CardKPITile.pa.yaml"><strong>YAML</strong></a> · <a href="KPI%20Action%20Card/">Paste steps</a></p>
    </td>
  </tr>
</table>

## Snippets

Snippets are ordinary controls, not components, so they paste straight onto a screen:

1. Open the YAML file, select all, and copy it. On GitHub, the **Copy raw file** button does this in one click.
2. In Power Apps Studio, select the screen (or a container) in **Tree view** where the controls should go.
3. Press **Ctrl+V**, or right-click and choose **Paste**. The first time, your browser asks for clipboard access; allow it.
4. Rename the pasted controls if you like, then follow the snippet's usage notes.

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="Accordion%20Gallery/"><img src="Accordion%20Gallery/assets/accordion_gallerydemo2.gif" alt="Screenshot of the Nested (Accordion) Gallery snippet" width="100%"></a>
      <h3><a href="Accordion%20Gallery/">Nested (Accordion) Gallery</a></h3>
      <p>Nested parent-child gallery (for example a Client with its Bookings) with expand and collapse all, plus per-row expansion to show the child items.</p>
      <p><sub><strong>Usage:</strong> Point galParent at your parent table and change the Filter() in galChild to match your relationship.</sub></p>
      <p><a href="Accordion%20Gallery/accordion-gallery.yaml"><strong>YAML</strong></a> · <a href="Accordion%20Gallery/">Paste steps</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="Fluent2%20Modern%20Nav/"><img src="Fluent2%20Modern%20Nav/assets/Fluent2LeftNav_card.png" alt="Screenshot of the Fluent 2 Modern Navigation snippet" width="100%"></a>
      <h3><a href="Fluent2%20Modern%20Nav/">Fluent 2 Modern Navigation</a></h3>
      <p>Left navigation menu built from Fluent 2 modern controls, with buttons, dividers, categories and dropdowns that hold child items.</p>
      <p><sub><strong>Usage:</strong> Set galNavigation's Items to a table that follows the menu schema in the README.</sub></p>
      <p><a href="Fluent2%20Modern%20Nav/fluent2-modern-nav.yaml"><strong>YAML</strong></a> · <a href="Fluent2%20Modern%20Nav/">Paste steps</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="Screen%20Layouts/"><img src="Screen%20Layouts/assets/layout-two-column-sidebar_card.png" alt="Screenshot of the Screen Layouts snippet" width="100%"></a>
      <h3><a href="Screen%20Layouts/">Screen Layouts</a></h3>
      <p>Responsive screen layouts built from auto-layout containers: a header, a main area with a section, a divider and two columns, and an optional collapsible sidebar.</p>
      <p><sub><strong>Usage:</strong> Paste the layout onto a blank screen, then put your controls in the column and section containers.</sub></p>
      <p><a href="Screen%20Layouts/layout-two-column-sidebar.yaml"><strong>With sidebar</strong></a> · <a href="Screen%20Layouts/layout-two-column-nosidebar.yaml"><strong>Without sidebar</strong></a> · <a href="Screen%20Layouts/customSideBar.yaml"><strong>Sidebar screen</strong></a> · <a href="Screen%20Layouts/">Paste steps</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="Status%20Icons/"><img src="Status%20Icons/assets/status_icons_card.png" alt="Screenshot of the Status Icons snippet" width="100%"></a>
      <h3><a href="Status%20Icons/">Status Icons</a></h3>
      <p>Gallery of inline SVG status icons with labels: Pending, Approved, Rejected and Needs Revision.</p>
      <p><sub><strong>Usage:</strong> Copy an icon's Image formula into your own gallery, or change the Items table to your statuses.</sub></p>
      <p><a href="Status%20Icons/status_icons.yaml"><strong>YAML</strong></a> · <a href="Status%20Icons/">Paste steps</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="Modern%20Button%20Icons/"><img src="Modern%20Button%20Icons/assets/iconGalleryCheatSheet_card.png" alt="Screenshot of the Modern Button Icons snippet" width="100%"></a>
      <h3><a href="Modern%20Button%20Icons/">Modern Button Icons</a></h3>
      <p>Cheat sheet gallery that shows every modern button icon with its name, for picking an Icon value quickly.</p>
      <p><sub><strong>Usage:</strong> Paste it into any app and browse. It is a reference, not something to ship.</sub></p>
      <p><a href="Modern%20Button%20Icons/iconGalleryCheatSheet.yaml"><strong>YAML</strong></a> · <a href="Modern%20Button%20Icons/">Paste steps</a></p>
    </td>
    <td width="50%"></td>
  </tr>
</table>

## Every component at a glance

| Component | Category | Name in Studio | Links |
| :- | :- | :- | :- |
| [Alphabet Picker](Alphabet%20Selector/) | Pickers and inputs | `cmp_AlphaGalleryVertical_v2` | [YAML](Alphabet%20Selector/cmp_AlphaGalleryVertical_v2.pa.yaml) |
| [Calendar](Calendar/) | Pickers and inputs | `cmp_Calendar` | [YAML](Calendar/cmp_Calendar.pa.yaml) |
| [Fluent 2 Modern Navigation](Fluent2%20Modern%20Nav/) | Snippets |  | [YAML](Fluent2%20Modern%20Nav/fluent2-modern-nav.yaml) |
| [Fluent 2 Nav Pane](Fluent2%20Toolbar%20Compact%20Nav/) | Navigation and layout | `Fluent2NavPane` | [YAML](Fluent2%20Toolbar%20Compact%20Nav/Fluent2NavPane.pa.yaml) |
| [Fluent 2 Pop-up](Fluent2PopUp/) | Status and feedback |  | [`.msapp` download](Fluent2PopUp/) |
| [Greeting](Greeting/) | Status and feedback | `cmp_Greeting` | [YAML](Greeting/cmp_Greeting.pa.yaml) |
| [Horizontal Progress Timeline - Modern](Progress%20Timeline/) | Status and feedback | `cmp_HorizontalProgressTimeline_Modern` | [YAML](Progress%20Timeline/cmp_HorizontalProgressTimeline_Modern.pa.yaml) |
| [KPI Action Card](KPI%20Action%20Card/) | KPIs and cards | `cmp_CardKPITile` | [YAML](KPI%20Action%20Card/cmp_CardKPITile.pa.yaml) |
| [KPI Cards](KPI%20Responsive%20Gallery%20Cards/) | KPIs and cards | `cmp_KPI_Gallery_Cards` | [YAML](KPI%20Responsive%20Gallery%20Cards/cmp_KPI_Gallery_Cards.pa.yaml) |
| [Menu](Menu/) | Navigation and layout | `cmp_MenuComponent` | [YAML](Menu/cmp_MenuComponent.pa.yaml) |
| [Message Banner](MessageBanner/) | Status and feedback | `cmp_MessageBanner` | [YAML](MessageBanner/cmp_MessageBanner.pa.yaml) |
| [Mobile Navigation Bar](Mobile%20Nav%20Bar/) | Navigation and layout | `cmp_MobileNavBar` | [YAML](Mobile%20Nav%20Bar/cmp_MobileNavBar.pa.yaml) |
| [Modern Button Icons](Modern%20Button%20Icons/) | Snippets |  | [YAML](Modern%20Button%20Icons/iconGalleryCheatSheet.yaml) |
| [Nested (Accordion) Gallery](Accordion%20Gallery/) | Snippets |  | [YAML](Accordion%20Gallery/accordion-gallery.yaml) |
| [No Data Screen](No%20Data%20Screen/) | Status and feedback | `cmp_NoData` | [YAML](No%20Data%20Screen/cmp_NoData.pa.yaml) |
| [Page Header](Page%20Header/) | Navigation and layout | `cmp_Header_v2` | [YAML](Page%20Header/cmp_Header_v2.pa.yaml) |
| [Primary Button](Primary%20Button/) | Pickers and inputs | `cmp_Button_Primary` | [YAML](Primary%20Button/cmp_Button_Primary.pa.yaml) |
| [Screen Layouts](Screen%20Layouts/) | Snippets |  | [With sidebar](Screen%20Layouts/layout-two-column-sidebar.yaml) · [Without sidebar](Screen%20Layouts/layout-two-column-nosidebar.yaml) · [Sidebar screen](Screen%20Layouts/customSideBar.yaml) |
| [Secondary Button](Secondary%20Button/) | Pickers and inputs | `cmp_Button_Secondary` | [YAML](Secondary%20Button/cmp_Button_Secondary.pa.yaml) |
| [Sortable Gallery Header](Sortable%20Gallery%20Header/) | Pickers and inputs | `cmp_SortGalHeader` | [YAML](Sortable%20Gallery%20Header/cmp_SortGalHeader.pa.yaml) |
| [Status Icons](Status%20Icons/) | Snippets |  | [YAML](Status%20Icons/status_icons.yaml) |
| [Vertical Progress Timeline - Modern](Progress%20Timeline/) | Status and feedback | `cmp_VerticalProgressTimeline_Modern` | [YAML](Progress%20Timeline/cmp_VerticalProgressTimeline_Modern.pa.yaml) |
| [Week Of Picker - Classic](WeekOfSelector/) | Pickers and inputs | `cmp_DateWeekOf_Classic` | [YAML](WeekOfSelector/cmp_DateWeekOf_Classic.pa.yaml) |
| [Week Of Picker - Modern](WeekOfSelector/) | Pickers and inputs | `cmp_Date_WeekOf_Modern` | [YAML](WeekOfSelector/cmp_Date_WeekOf_Modern.pa.yaml) |
| [Year, Month, Week Picker](YearMonthWeekOf/) | Pickers and inputs | `cmp_Date_Year_Month_WeekOf` | [YAML](YearMonthWeekOf/cmp_Date_Year_Month_WeekOf.pa.yaml) |

## Notes

- The Page Header component's logo and icon default to a blank image here, because a pasted copy has no media resource to point at. Set them to your own images.
- Several components use modern controls and Power Fx features that need a recent version of Power Apps Studio.
- All code is provided as-is under the repository's [MIT license](../LICENSE).
