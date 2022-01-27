"Ready-to-go" Samsung's AppBar.

<img loading="lazy" align="left" src="readme-resources/screenshots/toolbarlayout.gif" width="150"/>

```xml
<de.dlyt.yanndroid.oneui.layout.ToolbarLayout
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:layout="..."
    app:title="..."
    app:subtitle="..."
    app:expandable="..."
    app:expanded="..."
    app:navigationIcon="...">

</de.dlyt.yanndroid.oneui.layout.ToolbarLayout>
```
The children of this view can be at four different locations: on the **main screen**, in the **footer** (useful for views like BottomNavigationView), in the **appbar header** as a custom title or in the **root layout** (views like FAB). To specify the location of each child you can set the attribute ```app:layout_location``` of the child to either ```main_content``` (default), ```footer```, ```appbar_header``` or ```root```.

```app:title``` and ```app:subtitle``` can be used to set the title and subtitle of the AppBar and Toolbar. The AppBar status is set to expanded by default, you can simply set ```app:toolbar_expanded``` to false if you want it to be collapsed. You can also disable totally the CollapsingToolbar by setting ```app:toolbar_expandable``` to false. On small screens/dpi the toolbar will not expand anyway.

The drawable in ```app:navigationIcon="..."``` is the icon for the Toolbar Navigation Button. There are already a lot of stock OneUI [icons](#Icons) included in the library you can use.

To make sure that AppBar scrolling behavior works correctly, the child set in ```main_content``` should either be [RecyclerView](#RecyclerView) or [NestedScrollView](#NestedScrollView) with ```app:layout_behavior``` set to ```@string/sesl_appbar_scrolling_view_behavior```. The stock RecyclerView and NestedScrollView might also work but probably won't behave correctly.

For further customization you can use ```android:layout``` to apply your own layout to this view, but keep in mind that you should add all the views and ids which are in the default layout, or your app might crash.
<br clear="left"/>

## Methods
Return the Toolbar.
```java
public MaterialToolbar getToolbar()
```
Set the title of the AppBar/Toolbar.
```java
public void setTitle(CharSequence title)
public void setTitle(CharSequence expandedTitle, CharSequence collapsedTitle)
```
Set the subtitle of the AppBar (the collapsed subtitle will show if ```app:toolbar_expandable``` is false or the screen/dpi is too small and the app bar can't expand).
```java
public void setSubtitle(CharSequence subtitle)
```
Expand or collapse the AppBar with an optional animation.
```java
public void setExpanded(boolean expanded, boolean animate)
public boolean isExpanded()
```
Methods for the NavigationButton. For the badge use a number or ```ToolbarLayout.N_BADGE``` for a "N". As a tooltip  you can use ```R.string.sesl_navigate_up``` ("Navigate Up"), which is the default in all Samsung apps and also translated to 90 languages.
```java
public void setNavigationButtonIcon(Drawable navigationIcon)
public void setNavigationButtonTooltip(CharSequence tooltipText)
public void setNavigationButtonVisible(boolean visible)
public void setNavigationButtonBadge(int count)
public void setNavigationOnClickListener(OnClickListener listener)
```
Manage the Toolbar Menu. In the Menu resource file use ```app:showAsAction="always"``` to show the item as a Action instead of in the popup menu.
```java
public void inflateToolbarMenu(Menu menu)
public void inflateToolbarMenu(@MenuRes int menuRes)
public Menu getToolbarMenu()
public void setOnToolbarMenuItemClickListener(OnMenuItemClickListener listener)
```
SelectMode. Changes the layout of the Toolbar to the one you can see in any Samsung app, when you long click a list item. This will show a "All" checkbox, "x selected" counter as the title and a bottom menu (see [screenshot](readme-resources/screenshots/toolbarlayout_selectmode.png)). In the Menu resource file for the bottom menu use ```app:showAsAction="always"``` to show the item as a Action instead of in the "more" menu.
```java
public void showSelectMode()
public void dismissSelectMode()

public void setSelectModeCount(int count)
public void setSelectModeAllChecked(boolean checked)
public void setSelectModeAllCheckedChangeListener(CompoundButton.OnCheckedChangeListener listener)

public void setSelectModeBottomMenu(Menu menu, OnMenuItemClickListener listener)
public void setSelectModeBottomMenu(@MenuRes int menuRes, OnMenuItemClickListener listener)
public Menu getSelectModeBottomMenu()
```
SearchMode. Changes the layout of the Toolbar to a Search layout, with a text field and a voice input icon (see [screenshot](readme-resources/screenshots/toolbarlayout_searchmode.png)).
```java
public void showSearchMode()
public void dismissSearchMode()
public boolean isSearchMode()
public void setSearchModeListener(SearchModeListener listener)
```
:warning: For the voice input to work, you need to add this in your activity/fragment:
 ```java
 private ActivityResultLauncher<Intent> activityResultLauncher;
//onCreate:
activityResultLauncher = registerForActivityResult(new ActivityResultContracts.StartActivityForResult(), result -> toolbarLayout.onSearchModeVoiceInputResult(result));
//setSearchModeListener - onVoiceInputClick
activityResultLauncher.launch(intent);
 ```
Also add this in your manifest for api 30+:
```xml
<queries>
    <intent>
        <action android:name="android.speech.action.RECOGNIZE_SPEECH" />
    </intent>
</queries>
```