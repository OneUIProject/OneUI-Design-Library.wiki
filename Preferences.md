_de.dlyt.yanndroid.oneui.layout.PreferenceFragment_

Samsung's Preferences.

Attributes and usage are the same as Google's [PreferenceFragmentCompat](https://developer.android.com/reference/androidx/preference/PreferenceFragmentCompat) but you have to use ```de.dlyt.yanndroid.oneui.layout.PreferenceFragment``` instead. All the default preferences in androidx.preference are already included.

## Methods
Enable/disable rounded corners.
```java
public void seslSetRoundedCorner(boolean enabled)
```
Create and add a [[RelatedCard]] to the bottom of the Preferences.
```java
PreferencesRelatedCard relatedCard = createRelatedCard(context);
relatedCard.addButton("This", this)
            .addButton("That", this)
            .addButton("There", this)
            .show(this);
```

## Custom Preferences:

### SwitchPreferenceScreen

<img src="images/switchpreferencescreen.png" width="300"/>

Clickable SwitchPreference used to contain inner preferences, can be used in combination with [[SwitchBarLayout]].

```xml
<SwitchPreferenceScreen
    android:key="..."
    android:summary="..."
    android:title="..."/>
```

Both ```OnPreferenceClickListener``` and ```intent``` tag can be used to manage the behavior of the Preference when clicked.

### TipsCard

<img src="images/tipcard.png" width="300"/>

```xml
<TipsCardViewPreference
    android:key="..."
    android:summary="..."
    android:title="..." />
```

### ColorPickerPreference

<img src="images/colorpickerpreference.png" width="150"/> <img src="images/colorpicker_1.png" width="150"/> <img src="images/colorpicker_2.png" width="150"/>

```xml
<ColorPickerPreference
    android:defaultValue="..."
    android:key="..."
    android:title="..."
    app:pickerType="..."
    app:showAlphaSlider="..." />
```

```android:defaultValue```: default color string (ex. #FF2525)  
```app:pickerType```: classic or detailed  
```app:showAlphaSlider```: show transparency seekbar in classic picker type

### HorizontalRadioPreference
Samsung's Radio Preferences used in Light/Dark mode Settings and Resolution Settings.

<img src="images/horizontalradiopreference.png" width="300"/>

```xml
<HorizontalRadioPreference
    android:key="..."
    android:title="..."
    app:entriesImage="..."
    app:entries="..."
    app:entriesSubtitle="..."
    app:entryValues="..."
    app:viewType="..." />
```

```app:entriesImage```: array with drawables (to be used only with **image** viewType)  
```app:entries```: string array for the names  
```app:entriesSubtitle```: string array for the subtitle (to be used only with **noImage** viewType) 
```app:entriesValues```: string array for the values  
```app:viewType```: image or noImage

