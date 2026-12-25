# Message Banner

## Description

This Canvas App Component, built using Power Fx code, allows the user to display a message banner based on an error,warning, info, and success as desired.

![Image1](assets/messagebanners.png)

### **Inputs**

**SelectedID**  
Can be set to one of the following values based on the **ID** in the *Items* table:

- **1** = Warning  
- **2** = Error  
- **3** = Success  
- **4** = Info  

**Show Icon**  
Controls whether the SVG icon is displayed.  
(Default is true.)

**Message Text**  
Defaults to the message text from the *Items* table, unless customized by the user.

## Copy-Paste YAML

Component YAML can't be pasted straight onto a screen. In Power Apps Studio, open **Tree view > Components**, choose **+ New component**, select it, then press **Ctrl+V** with the YAML copied. See [all components](../README.md) for more detail:

- [Message Banner](cmp_MessageBanner.pa.yaml)
