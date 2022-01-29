_de.dlyt.yanndroid.oneui.view.TipPopup_

Create new instance:
```java
new TipPopup(view);
new TipPopup(view, mode);
```
```view``` is the view where the popup shows, ```mode``` can be **TipPopup.MODE_NORMAL** or **TipPopup.MODE_TRANSLUCENT**

## Methods
Show/Dismiss the popup, direction = **DIRECTION_TOP_LEFT**, **DIRECTION_TOP_RIGHT**, **DIRECTION_BOTTOM_LEFT**, **DIRECTION_BOTTOM_RIGHT**.
```java
public void show(int direction)
public boolean isShowing()
public void dismiss(boolean withAnimation)
```
Set popup text.
```java
public void setMessage(CharSequence message)
```
Set popup button text and listener.
```java
public void setAction(CharSequence actionText, View.OnClickListener listener)
```
Decide if you want to call the parent view onclick when touching the popup.
```java
public void semCallParentViewsOnClick(boolean needToCall)
```
Sets default status to expanded when popup is shown (must be called before show).
```java
public void setExpanded(boolean expanded)
```
Custom popup position.
```java
public void setTargetPosition(int x, int y)
```
Sets content description for the "?" icon.
```java
public void setHintDescription(CharSequence hintDescription)
```
Update the popup when the instance is already created/it is already shown.
```java
public void update()
public void update(int direction, boolean resetHintTimer)
```
Color methods
```java
public void setMessageTextColor(int color)
public void setActionTextColor(int color)
public void setBackgroundColor(int color)
public void setBackgroundColorWithAlpha(int color)
```
Sets the "?" color
```java
public void setBorderColor(int color)
```
Allows the popup window to extend beyond the bounds of the screen
```java
setPopupWindowClippingEnabled(boolean enabled)
```
Adds a listener that gets called when the popup changes state (dimissed, hint, expanded)
```java
setOnStateChangeListener(OnStateChangeListener changeListener)
```
Adds a listener that gets called when the popup is dismissed
```java
setOnDismissListener(OnDismissListener onDismissListener)
```