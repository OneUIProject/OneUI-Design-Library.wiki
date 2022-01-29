_de.dlyt.yanndroid.oneui.dialog.ClassicColorPickerDialog_  
_de.dlyt.yanndroid.oneui.dialog.DetailedColorPickerDialog_

There are two types of color pickers in this library, a simple one (ClassicColorPickerDialog) and a more advanced one (ClassicColorPickerDialog). Select the one which corresponds to your needs.

# 1.
ClassicColorPickerDialog  
<img src="images/colorpicker_c.png" width="200"/>

Create a new instance of the dialog.
```java
public ClassicColorPickerDialog(Context context, OnColorSetListener listener)
public ClassicColorPickerDialog(Context context, OnColorSetListener listener, int currentColor)
public ClassicColorPickerDialog(Context context, OnColorSetListener listener, int[] recentColors)
public ClassicColorPickerDialog(Context context, OnColorSetListener listener, int currentColor, int[] recentColors)
```

```listener```: listener for when color is set  
```currentColor```: choose the default color  
```recentColors```: string array for starting recent colors  
*remember recentColors are automatically handled by colorpicker later, this param is just for when you initialize the picker from 0*

## Methods
Returns the current ColorPicker widget instance.
```java
public SeslColorPicker getColorPicker()
```
Set a new default color and add it to recent colors.
```java
public void setNewColor(int newColor)
```
Enable color transparency seekbar.
```java
public void setTransparencyControlEnabled(boolean enabled)
```

# 2.
DetailedColorPickerDialog  
<img src="images/colorpicker_1.png" width="200"/> <img src="images/colorpicker_2.png" width="200"/>



Create a new instance of the dialog.
```java
public DetailedColorPickerDialog(Context context, OnColorSetListener listener)
public DetailedColorPickerDialog(Context context, OnColorSetListener listener, int currentColor)
public DetailedColorPickerDialog(Context context, OnColorSetListener listener, int[] recentColors)
public DetailedColorPickerDialog(Context context, OnColorSetListener onColorSetListener, int currentColor, int[] recentColors)
public DetailedColorPickerDialog(Context context, OnColorSetListener listener, int currentColor, int[] recentColors, boolean initOpacity)
```



```listener```: listener for when color is set  
```currentColor```: choose the default color  
```recentColors```: string array for starting recent colors  
```initOpacity```: initializes color transparency seekbar, needed by ```setTransparencyControlEnabled`()``` to work  
*remember recentColors are automatically handled by colorpicker later, this param is just for when you initialize the picker from 0*

## Methods
Returns the current ColorPicker widget instance.
```java
public SeslColorPicker getColorPicker()
```
Disables colors swatch.
```java
public void setOnlySpectrumMode()
```
Set a new default color and add it to recent colors.
```java
public void setNewColor(int newColor)
```
Enable color transparency seekbar.
```java
public void setTransparencyControlEnabled(boolean enabled)
```