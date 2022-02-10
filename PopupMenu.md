_de.dlyt.yanndroid.oneui.menu.PopupMenu_

Create a PopupWindow Menu with it's anchor.

<img src="images/popupmenu.jpg" width="150"/>

```java
PopupMenu popupMenu = new PopupMenu(view);
```

## Methods
Inflate a menu resource or a Menu (de.dlyt.yanndroid.oneui.menu.Menu).
```java
public void inflate(@MenuRes int menuRes)
public void inflate(@MenuRes int menuRes, CharSequence title)
public void inflate(Menu menu)
public void inflate(Menu menu, CharSequence title)
```
Get the inflated menu.
```java
public Menu getMenu()
```
Set the menu item click and update listener.
```java
public void setPopupMenuListener(PopupMenuListener listener)
```
Show a divider between menu groups.
```java
public void setGroupDividerEnabled(boolean enabled)
```
Set a custom animation set.
```xml
<!-- styles.xml -->
<style name="MenuPopupAnimStyle" parent="@android:style/Animation">
    <item name="android:windowEnterAnimation">@anim/sesl_menu_popup_enter</item>
    <item name="android:windowExitAnimation">@anim/sesl_menu_popup_exit</item>
</style>

<style name="BottomMenuPopupAnimStyle" parent="@android:style/Animation">
...
```
```java
public void setAnimationStyle(int animationStyle)
```
Show and dismiss the popup.
```java
public void show()
public void show(int xoff, int yoff) //with offset
public void dismiss()
public boolean isShowing()
```
Enable blur background (only Android 12+)
```java
public void setBlurEffectEnabled(boolean enabled)
```