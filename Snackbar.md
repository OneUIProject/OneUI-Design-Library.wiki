_de.dlyt.yanndroid.oneui.view.Snackbar_

Samsung's Snackbar.

<img src="images/snackbar.png" width="300"/>

Same usage as the default [Snackbar](https://developer.android.com/reference/com/google/android/material/snackbar/Snackbar):
```java
Snackbar.make(view, "Text label", Snackbar.LENGTH_SHORT).setAction("Action", new View.OnClickListener() {
    @Override
    public void onClick(View v) {
        //onClick
    }
}).show();
```