_de.dlyt.yanndroid.oneui.dialog.ProgressDialog_

Samsung's Alert Dialog with Progress.

<img src="images/progressdialog_1.png" height="150"/> <img src="images/progressdialog_2.png" height="150"/>

Usage is the same as [[AlertDialog]] but with additional methods.

## Methods
Get/set the Progress drawables.
```java
public void setProgressDrawable(Drawable d)
public void setIndeterminateDrawable(Drawable d)
```

Get/set Progress indeterminate status.
```java
public boolean isIndeterminate()
public void setIndeterminate(boolean indeterminate)
```

Get/set Progress Style. Value can either be ```STYLE_SPINNER```, ```STYLE_HORIZONTAL``` or ```STYLE_CIRCLE_ONLY```.
```java
public void setProgressStyle(int style)
```

Get/set ProgressBar progress (in case you're using ```STYLE_HORIZONTAL```).
```java
public int getProgress()
public void setProgress(int value)
public int getSecondaryProgress()
public void setSecondaryProgress(int secondaryProgress)
public int getMax()
public void setMax(int max)
public void incrementProgressBy(int diff)
public void incrementSecondaryProgressBy(int diff)
public void setProgressNumberFormat(String format)
public void setProgressPercentFormat(NumberFormat format)
```