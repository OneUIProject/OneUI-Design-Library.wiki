_de.dlyt.yanndroid.oneui.widget.TabLayout_

Samsung's TabLayout.

<img src="images/bottomnavigationview.jpg" width="300"/>

```xml
<de.dlyt.yanndroid.oneui.widget.TabLayout
    android:layout_width="match_parent"
    android:layout_height="wrap_content" />
```

If you want to set it up with a ViewPager you'll have to use the [[ViewPager]] bundled in the library, the usage is the same as Google's [TabLayout](https://developer.android.com/reference/com/google/android/material/tabs/TabLayout).

## Methods
Add a custom ImageButton like in Samsung's Gallery (as seen in screenshot).
```java
public void addTabCustomButton(Drawable icon, CustomButtonClickListener listener)
```
Set the style to:  
<img src="images/tablayout.png" width="300"/>
```java
public void seslSetSubTabStyle()
```
Show a badge.
```java
public void seslShowDotBadge(int index, boolean show)

public void seslShowBadge(int index, boolean show, String text)
public void seslShowBadge(int index, boolean show, String text, String contentDescription)
```