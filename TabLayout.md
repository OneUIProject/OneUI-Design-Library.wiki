_de.dlyt.yanndroid.oneui.widget.TabLayout_

Samsung's TabLayout.

<img src="images/bottomnavigationview.jpg" width="300"/>

```xml
<de.dlyt.yanndroid.oneui.widget.TabLayout
    android:layout_width="match_parent"
    android:layout_height="wrap_content" />
```

If you want to set it up with a ViewPager you'll have to use the [[ViewPager]] ([implementation](https://developer.android.com/reference/com/google/android/material/tabs/TabLayoutMediator)) bundled in the library, the usage is the same as Google's [TabLayout](https://developer.android.com/reference/com/google/android/material/tabs/TabLayout).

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

public void seslShowBadge(int index, boolean show, int badge)
public void seslShowBadge(int index, boolean show, String text)
public void seslShowBadge(int index, boolean show, String text, String contentDescription)
```
Set Colors.
```java
public void seslSetTabSubTextColors(ColorStateList color)
public void seslSetTabSubTextColors(int defaultColor, int selectedColor)
public ColorStateList seslGetTabSubTextColors()

public void seslSetBadgeColor(@ColorInt int color)
public void seslSetBadgeTextColor(@ColorInt int color)

public void seslSetSubTabSelectedIndicatorColor(@ColorInt int color)
```
Set Sizes.
```java
public void seslSetIconTextGap(int gap)
public void seslSetSubTabIndicatorHeight(int height)
public void seslSetTabWidth(int width)
```

## Tab
Returns tab title/subtext textview (only for sub tabs).
```java
public TextView seslGetTextView()
public TextView seslGetSubTextView()
```
Set sub text (only for sub tabs).
```java
public CharSequence seslGetSubText()
public Tab seslSetSubText(@Nullable CharSequence subText)
```
Samsung's Tab has two additional modes (not working in RTL currently):
- SESL_MODE_FIXED_AUTO: auto switch to scrollable mode, tabs have all the same size
- SESL_MODE_WEIGHT_AUTO: auto switch to scrollable mode, tabs have individual size depending the content
```java
public void setTabMode(@Mode int mode)
public int getTabMode()
```