<p align="center">
<img loading="lazy" src="images/wikiheader.png"/>
</p>

# Documentation

:warning: Wiki currently in development

- Button
- CardView
- CheckBox
- EditText
- ProgressBar
- RadioButton
- SeekBar
- Spinner
- Switch

In general, most of the views are styled automatically when you apply the theme in AndroidManifest.xml, the usage of the custom views in the library however is needed to achieve the best results. If you're building apps specifically for Samsung devices, also check [this](#For-Samsung-devices) out.

## Themes
### OneUI 4
- Main: ```android:theme="@style/OneUITheme"```
- Splash: ```android:theme="@style/OneUISplashTheme"```
- About: ```android:theme="@style/OneUIAboutTheme"```
### OneUI 3
- Main: ```android:theme="@style/OneUI3Theme"```
- Splash: ```android:theme="@style/OneUI3SplashTheme"```
- About: ```android:theme="@style/OneUI3AboutTheme"```

## Layouts
- [[AboutPage]]
- ..[[DrawerLayout]]
- [[Preferences]]
- [[SplashView]]
- ..[[SwitchBarLayout]]
- ..[[ToolbarLayout]]

## Views/Widgets
- [[Button]]
- [[NestedScrollView]]
- [[PopupMenu]]
- [[ProgressBar]]
- ..[[RecyclerView]]
- [[RelatedCard]]
- [[Round-Layouts]]
- [[SeekBar]]
- [[Snackbar]]
- [[Spinner]]
- [[SwipeRefreshLayout]]
- [[Switch]]
- [[SwitchBar]]
- ..[[TabLayout]]
- ..[[TipPopup]]
- [[Tooltip]]
- [[ViewPager]]
- ..[[ViewPager2]]

## Dialogs
- [[AlertDialog]]
- ..[[ColorPickerDialog]]
- [[ProgressDialog]]

</br>
</br>

# Issues

## Proguard

If you encounter problems with Proguard (missing classes), see this [Issue](https://github.com/Yanndroid/OneUI-Design-Library/issues/53) by [AlirezaIvaz](https://github.com/AlirezaIvaz).

## Preview render problem
Some custom views might not render in the preview, because this library is using a font (```sec-roboto-light```), which Android Studio (and other IDEs probably too) don't know. To temporarily bypass this problem you can simply add 
```xml
<string name="sesl_font_family_regular">sans-serif</string>
```
to your strings.xml. But don't forget to remove it afterwards for your release. Thanks to [roynatech2544](https://github.com/roynatech2544), for reporting this issue.

</br>

# For Samsung devices

In order to enable even more UI elements on Samsung devices, two flags can be used:
- In AndroidManifest.xml, add the following flags inside the "application" tag:
```xml
<application
    ...>
        <!-- enable Samsung UI elements -->
        <meta-data android:name="SamsungBasicInteraction" android:value="SEP10"/>
        <!-- disable icon squircle container -->
        <meta-data android:name="com.samsung.android.icon_container.has_icon_container" android:value="true"/>
        <!-- Samsung adaptive-icon (?) -->
        <meta-data android:name="com.samsung.android.icon_container.feature_appicon" android:value="ADAPTIVEICON_SHADOW"/>
        ...
</application>
```
- This one requires decompiling your app manually with [apktool](https://github.com/iBotPeaches/Apktool); replace manually the parent in ```Platform.V21.AppCompat``` and ```Platform.V25.AppCompat``` themes in the following files:
```
res/values/styles.xml
res/values-v25/styles.xml
```
...with ```Theme.DeviceDefault.NoActionBar```.

# Changelog

<details>
<summary>2.2.1</summary>

- OneUI4++ (views, colors, fonts, themes)
- PopupMenu improvements
- fixes & minor changes

</details>

<details>
<summary>2.2.0</summary>

- OneUI4++ (huge thanks to [BlackMesa123](https://github.com/BlackMesa123))
    - AppBar/Toolbar
    - Edge effect
    - TabLayout/BottomNavigationView
    - SwipeRefreshLayout
    - EditText
    - and more...
- ToolbarLayout & PopupMenu/Menu improvements
- icons++ (OneUI4)
- fixes & minor changes

</details>

<details>
<summary>2.1.1</summary>

- ThemeColor > ThemeUtil
- dark mode fix (ThemeUtil)
- Button/AboutPage improvements
- preference notifyChanged()
- ToolbarLayout getToolbarMenuItemView()
- OneUI4 Switch
- minor changes

</details>

<details>
<summary>2.1.0</summary>

- seekbar vertical and improved
- toolbar improvements 
    - SearchMode
    - SelectMode
    - custom Title & collapsed subtitle
    - toolbar menu
- swipeRefreshLayout
- PopupMenu improvements
- some OneUI 4 stuff
- crash fixes
- icons++

</details>

<details>
<summary>2.0.1</summary>

- fixed:
    - scroll behavior on clickable views
    - aboutpage button font and ripple 
    - popupmenu going beyond screen
    - drawerLayout back click closes drawer
    - crash on small screens/dpi
- icons++
- Spinner
- BottomNavigationView improvements

</details>

<details>
<summary>2.0.0</summary>

- contributions from BlackMesa123:
    - AppBarLayout (& friends)
    - Preferences
    - Classic Color Picker
    - Dialogs
    - Tooltip
    - TabLayout
    - BottomNavigationView
    - Layouts rework
    - NestedScrollView, RecyclerView, Round Layouts
    - and much more (most of the stuff in this release)
- a lot of fixes and improvements
- support for api 21+
- Snackbar & PopupMenu
- more icons
- now available on mavencentral

</details>

<details>
<summary>1.3.0</summary>

- renamed library
- getView methode added
- splash screen display size fix
- minor changes

</details>

<details>
<summary>1.2.2</summary>

- Scrollbar
- AboutPage
- RelatedCard
- corner fix
- language update
- customizable splash animation
- expanded attribute for toolbar
- fixed landscape toolbar height
- improved orientation switching
- button text fix
- status & navigation bar dim on drawer slide
- added changelog to readme

</details>

<details>
<summary>1.2.1</summary>

- landscape support
- tablet support
- dex support
- expandable attribute for toolbar
- toolbar subtitle color
- added Header style

</details>

<details>
<summary>1.2.0</summary>

- colorPicker
- color Changer
- readme finished
- much more icons
- rtl support
- translated to 90 languages

</details>

<details>
<summary>1.1.3 - 1.0.0</summary>

- initial release/publish
- most of the stuff (I don't remember anymore...)

</details>
<br/>