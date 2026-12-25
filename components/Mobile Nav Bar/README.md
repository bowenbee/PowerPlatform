# Mobile Navigation Bar

![Mobile Navigation Bar](assets/cmp_MobileNavBar.png)

Floating pill-shaped bottom navigation bar for mobile layouts, with SVG icons, an active indicator and a SelectedItem output.

**Usage:** Set NavItems (ID, Title, IconSvg inner markup) and handle taps with OnItemSelect. Each screen has its own copy of the bar, so on each screen set DefaultSelectedID to the ID of that screen's item. Otherwise the highlight goes back to item 1 after you navigate.

## Add it to your app

**YAML:** [`cmp_MobileNavBar.pa.yaml`](cmp_MobileNavBar.pa.yaml)

Component YAML can't be pasted straight onto a screen. Add it as a new component first:

1. Open the YAML file, select all, and copy it. On GitHub, the **Copy raw file** button does this in one click.
2. In Power Apps Studio, open **Tree view > Components** and choose **+ New component**.
3. Select the new component in the tree, then press **Ctrl+V**.
4. Rename it if you like, then add it to a screen from the **Insert** pane under **Library components** or **Components**.

All code is provided as-is under the repository's [MIT license](../../LICENSE). [Back to all components](../README.md)
