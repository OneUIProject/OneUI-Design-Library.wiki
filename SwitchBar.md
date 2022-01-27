_de.dlyt.yanndroid.oneui.widget.SwitchBar_

Samsung's SwitchBar, same as the one you find in OneUI System Settings app.

<img src="images/switchbar.gif" width="300"/>

```xml
<de.dlyt.yanndroid.oneui.widget.SwitchBar
    android:layout_width="match_parent"
    android:layout_height="wrap_content" />
```

There is also the [[SwitchBarLayout]], a combination of [[ToolbarLayout]] and this SwitchBar.

## Methods
On and Off text resource id for the SwitchBar (default will be "On" and "Off").
```java
public void setSwitchBarText(int i, int i2)
```
Enable/disable the SwitchBar.
```java
public void setEnabled(boolean z)
```
Visibility of the ProgressBar in the SwitchBar.
```java
public void setProgressBarVisible(boolean z)
```
SwitchBar Listener.
```java
public void addOnSwitchChangeListener(OnSwitchChangeListener onSwitchChangeListener)
```