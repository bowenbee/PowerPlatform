# Purpose

This component, created using **Power Fx**, was inspired by the **Business Process Flow Progress Stage Control** found in model driven apps.  
This canvas app component allows users to step through various stages, moving the timeline forward or backward.  
The component uses SVGs to indicate when a step is **Not Started**, **Active** or **Completed**. Practical use-cases can be for multi step forms and more complex data entry processes where items may sit at a certain stage for a period of time.

I originally blogged about this component [here](https://powerrightsolutions.com/creating-a-process-bar-component-in-canvas-apps).

![Image1](assets/ProgressBarEx1.png)

An example with an ordering process timeline

![Image1](assets/ProgressBarEx2.gif)

## Custom Input Properties

These are the properties of the copy-paste YAML versions (`cmp_HorizontalProgressTimeline_Modern` and `cmp_VerticalProgressTimeline_Modern`).

| Property             | Type    | Description                                              |
|----------------------|---------|----------------------------------------------------------|
| Table Data           | Table   | The stages to show. Each row needs `Stage` (number), `Title` (text) and `IsComplete` (true/false). |
| Active Stage         | Record  | The row from Table Data for the current stage, for example `LookUp(colStages, Stage = varCurrentStage)`. |
| Active Step Image    | Image   | SVG image used for the *active* stage.                  |
| Complete Image       | Image   | SVG image used for a *completed* stage.                 |
| In Progress Image    | Image   | SVG image used for a stage that hasn't started yet.     |
| Color Theme          | Record  | Hex colors as text: `{Primary: "#115EA3", Gray: "#444444"}`. |
| Font Size            | Number  | Font size of the stage titles. Horizontal timeline only. |
| Sort Descending      | Boolean | Shows the last stage at the top. Vertical timeline only. |

The YAML versions have no events or outputs. Move between stages with your own buttons, as below.

> [!NOTE]
> The [blog post](https://powerrightsolutions.com/creating-a-process-bar-component-in-canvas-apps/) was written for an earlier version. If you are following it:
>
> - **OnNextStage** and **OnPriorStage** are gone. Use your own Next and Previous buttons, as in [step 4](#4-add-next-and-previous-buttons).
> - **Active Stage Number** is now **Active Stage**, which takes the stage row: `LookUp(colStages, Stage = varCurrentStage)`.
> - **StageOutput** is gone. Read the current stage from your variable instead, for example `LookUp(colStages, Stage = varCurrentStage).Title` for a status label or a Patch.

# How to Use

## 1. Create the stages and the current stage variable

Add this to App.OnStart or the screen's OnVisible:

```powerfx
ClearCollect(
    colStages,
    Table(
        {Stage: 1, Title: "Paid"},
        {Stage: 2, Title: "Processed"},
        {Stage: 3, Title: "Shipped"},
        {Stage: 4, Title: "Out for Delivery"},
        {Stage: 5, Title: "Delivered"}
    )
);
Set(varCurrentStage, 1)
```

## 2. Add the component

Paste the YAML as a new component (see [Copy-Paste YAML](#copy-paste-yaml) below), then add it to a screen.

## 3. Set the custom properties

- **Table Data**, marking every stage before the current one as complete:

```powerfx
AddColumns(colStages, IsComplete, Stage < varCurrentStage)
```

- **Active Stage**:

```powerfx
LookUp(colStages, Stage = varCurrentStage)
```

## 4. Add Next and Previous buttons

Next button OnSelect:

```powerfx
Set(
    varCurrentStage,
    Min(
        varCurrentStage + 1,
        CountRows(colStages)
    )
)
```

Previous button OnSelect:

```powerfx
Set(
    varCurrentStage,
    Max(
        varCurrentStage - 1,
        1
    )
)
```

## Copy-Paste YAML

Component YAML can't be pasted straight onto a screen. In Power Apps Studio, open **Tree view > Components**, choose **+ New component**, select it, then press **Ctrl+V** with the YAML copied. See [all components](../README.md) for more detail:

- [Horizontal Progress Timeline](cmp_HorizontalProgressTimeline_Modern.pa.yaml)
- [Vertical Progress Timeline](cmp_VerticalProgressTimeline_Modern.pa.yaml)
