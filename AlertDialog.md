_de.dlyt.yanndroid.oneui.dialog.AlertDialog_

Samsung's AlertDialogs.

<img src="images/alertdialog_2.png" width="300"/> <img src="images/alertdialog_3.png" width="300"/>  
<img src="images/alertdialog_1.png" width="300"/> <img src="images/alertdialog_4.png" width="300"/>

Usage is the same as the default [AlertDialog](https://developer.android.com/reference/android/app/AlertDialog), with a few additional Methods for the Builder.

## Methods
Set the color of the button.
```java
public Builder setPositiveButtonColor(@ColorInt int color)
public Builder setNegativeButtonColor(@ColorInt int color)
public Builder setNeutralButtonColor(@ColorInt int color)
```
Show a ProgressBar at the button's position on click. If you apply this, don't forget to dismiss the dialog after your process is done.
```java
public Builder setPositiveButtonProgress(boolean progress)
public Builder setNegativeButtonProgress(boolean progress)
public Builder setNeutralButtonProgress(boolean progress)
```