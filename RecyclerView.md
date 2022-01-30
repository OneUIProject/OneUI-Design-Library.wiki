_de.dlyt.yanndroid.oneui.view.RecyclerView_

Samsung's RecyclerView, heavily used in their apps.

```xml
<de.dlyt.yanndroid.oneui.view.RecyclerView
    android:layout_width="match_parent"
    android:layout_height="match_parent" />
```
Attributes and usage are the same as Google's [RecyclerView](https://developer.android.com/reference/androidx/recyclerview/widget/RecyclerView).

## Methods
Enable Samsung's FastScroller. <img src="images/fastscroller.png" height="30"/>
```java
public void seslSetFastScrollerEnabled(boolean enabled)
public void seslSetFastScrollerEventListener(RecyclerView.SeslFastScrollerEventListener listener)
```
Enable Samsung's Go To Top button. <img src="images/gototop.png" height="30"/>
```java
public void seslSetGoToTopEnabled(boolean enabled)
public void seslSetGoToTopBottomPadding(int padding)
public void seslSetOnGoToTopClickListener(RecyclerView.SeslOnGoToTopClickListener listener)
```
Round the corners of the last item.
```java
public void seslSetLastRoundedCorner(boolean enabled)
```
Fill the background at the bottom after the last item with the app background color.
```java
public void seslSetFillBottomEnabled(boolean enabled)
public void seslSetFillBottomColor(int color)
```

Samsung also customized RecyclerView.ItemDecoration class by adding a call to **onDispatchDraw** method of the View. Overriding the ```seslOnDispatchDraw``` method lets you customize even more your list/grid view. You can find an example of it [here](https://github.com/Yanndroid/OneUI-Design-Library/blob/1e110958151a93647b71b80c68e54949a3a0691a/app/src/main/java/de/dlyt/yanndroid/oneuiexample/tabs/IconsTab.java#L298).

## IndexScrollView
_todo add screenshot_

```xml
<FrameLayout
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <de.dlyt.yanndroid.oneui.view.RecyclerView
        android:layout_width="match_parent"
        android:layout_height="match_parent" />

    <de.dlyt.yanndroid.oneui.view.IndexScrollView
        android:layout_width="match_parent"
        android:layout_height="match_parent" />

</FrameLayout>
```
Simple usage:
```java
public void syncWithRecyclerView(RecyclerView recyclerView, List<String> itemNames, boolean useLetters)
```