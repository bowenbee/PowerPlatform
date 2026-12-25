# Secondary Button

![Secondary Button](assets/cmp_Button_Secondary.png)

Secondary button with a transparent center and a gradient outline ring. Light/dark mode, configurable text, colors, radius and tooltip.

**Usage:** Handle clicks with the OnSelect event.

**Icon only:** when the button is narrower than **Icon Visible Width**, only the icon shows. The text is hidden but still read by screen readers.

**Updating from an older version:** buttons you added before this version keep their old formulas for **HTML Value**, which can show the button in grey or ignore dark mode. Reset those properties, or add the button again.

## Add it to your app

**YAML:** [`cmp_Button_Secondary.pa.yaml`](cmp_Button_Secondary.pa.yaml)

Component YAML can't be pasted straight onto a screen. Add it as a new component first:

1. Open the YAML file, select all, and copy it. On GitHub, the **Copy raw file** button does this in one click.
2. In Power Apps Studio, open **Tree view > Components** and choose **+ New component**.
3. Select the new component in the tree, then press **Ctrl+V**.
4. Rename it if you like, then add it to a screen from the **Insert** pane under **Library components** or **Components**.

All code is provided as-is under the repository's [MIT license](../../LICENSE). [Back to all components](../README.md)
