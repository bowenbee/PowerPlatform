# Screen Layouts

Responsive screen layouts built from auto-layout containers: a header, a main area with a section, a divider and two columns, and an optional collapsible sidebar.

**Usage:** Paste the layout onto a blank screen, then put your controls in the column and section containers.

### Two-column layout with sidebar

![Two-column layout with sidebar](assets/layout-two-column-sidebar.png)

[`layout-two-column-sidebar.yaml`](layout-two-column-sidebar.yaml)

### Two-column layout without sidebar

![Two-column layout without sidebar](assets/layout-two-column-nosidebar.png)

[`layout-two-column-nosidebar.yaml`](layout-two-column-nosidebar.yaml)

### Custom sidebar screen

[`customSideBar.yaml`](customSideBar.yaml)

This one is a whole screen (it starts with `Screens:`), not a set of controls. Power Apps pastes controls, so copy the `con_Screen` block and everything under it, remove its extra indentation, and paste that onto a blank screen.

## Add it to your app

**YAML:** [`layout-two-column-sidebar.yaml`](layout-two-column-sidebar.yaml) (Two-column layout with sidebar)

**YAML:** [`layout-two-column-nosidebar.yaml`](layout-two-column-nosidebar.yaml) (Two-column layout without sidebar)

**YAML:** [`customSideBar.yaml`](customSideBar.yaml) (Custom sidebar screen)

1. Open the YAML file, select all, and copy it. On GitHub, the **Copy raw file** button does this in one click.
2. In Power Apps Studio, select the screen (or a container) in **Tree view** where the controls should go.
3. Press **Ctrl+V**, or right-click and choose **Paste**. The first time, your browser asks for clipboard access; allow it.
4. Rename the pasted controls if you like, then follow the usage notes above.

All code is provided as-is under the repository's [MIT license](../../LICENSE). [Back to all components and snippets](../README.md)
