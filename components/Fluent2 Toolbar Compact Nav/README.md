# Fluent 2 Compact Toolbar Control Navigation

## Description

This Canvas App Component is built using Power Fx code, uses a compact left navigation menu based on the modern toolip control.

## Reference

![Preview](assets/compact-nav-example.png)

[Watch on YouTube](https://www.youtube.com/watch?v=zR8uiyd7Vm0)

## Highlighting the current item

The pane highlights one item for the current screen. It uses, in order:

1. **Selected Item Key** (`SelectedItemKey`), if you set it to an `ItemKey` from `NavItems` whose `ItemScreen` is the current screen.
2. The item last clicked in this copy of the pane.
3. The first item in `NavItems` for the current screen.

Each screen has its own copy of the pane, so a click on one screen isn't seen by the copy on the next screen. If several items open the same screen, set `SelectedItemKey` (for example from a variable set before you navigate) so the right one is highlighted.

## Copy-Paste YAML

Component YAML can't be pasted straight onto a screen. In Power Apps Studio, open **Tree view > Components**, choose **+ New component**, select it, then press **Ctrl+V** with the YAML copied. See [all components](../README.md) for more detail:

- [Fluent 2 Nav Pane](Fluent2NavPane.pa.yaml)
