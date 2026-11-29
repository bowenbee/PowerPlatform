# Nested (Accordion) Gallery

![Preview](assets/accordion_gallerydemo2.gif)

## Description

This YAML configuration defines a **nested parent-child gallery** for displaying related records (for example, a *Client* with multiple *Bookings*).  
The gallery supports both **expand/collapse all** functionality and **individual row expansion** to show child items for the selected parent record.

## Usage Instructions

1. **Set the Parent Gallery (`galParent`) Items property**  
   Replace the sample data with a single-column record table representing the parent dataset.

2. **Configure the Child Gallery (`galChild`) Items property**  
   - Update the table reference inside the `With()` function.  
   - Ensure the parent lookup value exists in the table (e.g., a Client reference).  
   - Modify the `Filter()` function to match the correct relationship property (for example:  
     `Filter(DATA, Client = ThisItem.Client)`).

3. **Adjust Styling and Formatting**  
   Customize colors, borders, icons, and layout as needed to match your app’s design.

## Add it to your app

**YAML:** [`accordion-gallery.yaml`](accordion-gallery.yaml)

1. Open the YAML file, select all, and copy it. On GitHub, the **Copy raw file** button does this in one click.
2. In Power Apps Studio, select the screen (or a container) in **Tree view** where the controls should go.
3. Press **Ctrl+V**, or right-click and choose **Paste**. The first time, your browser asks for clipboard access; allow it.
4. Rename the pasted controls if you like, then follow the usage notes above.

All code is provided as-is under the repository's [MIT license](../../LICENSE). [Back to all components and snippets](../README.md)
