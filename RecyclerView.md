_de.dlyt.yanndroid.oneui.view.RecyclerView_

Samsung's RecyclerView, heavily used in their apps.

```xml
<de.dlyt.yanndroid.oneui.view.RecyclerView
    android:layout_width="match_parent"
    android:layout_height="match_parent" />
```
Attributes and usage are the same as Google's [RecyclerView](https://developer.android.com/reference/androidx/recyclerview/widget/RecyclerView).

## Methods
Round the corners of the last item.
```java
public void seslSetLastRoundedCorner(boolean enabled)
```
Fill the background at the bottom after the last item with the app background color.
```java
public void seslSetFillBottomEnabled(boolean enabled)
public void seslSetFillBottomColor(int color)
```
Set keyboard ctrl key as pressed.
```java
public void seslSetCtrlkeyPressed(boolean pressed)
```
Find the child view in the specified screen coordinates.
```java
public View seslFindNearChildViewUnder(float var1, float var2)
```
Enable smooth scroll in Samsung OverScroller (only for Samsung devices with Android 8+)
```java
public void seslSetSmoothScrollEnabled(boolean enabled)
```

Samsung also customized RecyclerView.ItemDecoration class by adding a call to **onDispatchDraw** method of the View. Overriding the ```seslOnDispatchDraw``` method lets you customize even more your list/grid view. You can find an example of it [here](https://github.com/Yanndroid/OneUI-Design-Library/blob/1e110958151a93647b71b80c68e54949a3a0691a/app/src/main/java/de/dlyt/yanndroid/oneuiexample/tabs/IconsTab.java#L298).

## FastScroller.
<img src="images/fastscroller.jpg" height="30"/>

```java
public void seslSetFastScrollerEnabled(boolean enabled)
public boolean seslIsFastScrollerEnabled()
public void seslSetFastScrollerEventListener(RecyclerView.SeslFastScrollerEventListener listener)
public void seslSetFastScrollerThreshold(float threshold)
```
## Go To Top button.
<img src="images/gototop.png" height="30"/>

```java
public void seslSetGoToTopEnabled(boolean enabled)
public void seslSetGoToTopBottomPadding(int padding)
public int seslGetGoToTopBottomPadding()
public void seslSetOnGoToTopClickListener(RecyclerView.SeslOnGoToTopClickListener listener)
public void showGoToTop()
```
Show edge effect used when go to top is clicked with a custom delay (delayMillis).
```java
public void seslShowGoToTopEdge(int delayMillis)
```

## Index tip
*requires SectionIndexer to be implemented in the adapter*

<img src="images/indextip.jpg" height="30"/>

```java
public void seslSetIndexTipEnabled(boolean enabled)
public boolean seslIsIndexTipEnabled()
```
Update index tip position, can be called for ex. in onConfigurationChanged
```java
public void seslUpdateIndexTipPosition()
```

## IndexScrollView
<img align="left" src="images/indexscrollview.png" width="70"/>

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

<br clear="left"/>

Simple usage:
```java
public void syncWithRecyclerView(RecyclerView recyclerView, List<String> itemNames, boolean useLetters)
```

## SelectMode
"Scroll-select" items in a list, like all oneui apps.
- also check out [[ToolbarLayout#SelectMode]]
- your item view needs a checkbox
- see a full example [here](https://github.com/Yanndroid/OneUI-Design-Library/blob/master/app/src/main/java/de/dlyt/yanndroid/oneuiexample/tabs/IconsTab.java)

<img align="left" src="images/toolbarlayout_selectmode.png" width="150"/>

Start selectMode (use this on long press item).
```java
public void seslStartLongPressMultiSelection()
```
Listener. Will give you the position of the toggeled item in ```onItemSelected```.
```java
public void seslSetLongPressMultiSelectionListener(SeslLongPressMultiSelectionListener listener)
public final SeslLongPressMultiSelectionListener getLongPressMultiSelectionListener()
```

<br clear="left"/>

## SPen
Switch between S Pen and finger touch slop.
```java
public void seslSetPagingTouchSlopForStylus(boolean use)
public boolean seslIsPagingTouchSlopForStylusEnabled()
```
Enable scrolling with S Pen hovering.
```java
public void seslSetHoverScrollEnabled(boolean enabled)
```
Set S Pen hover scrolling area top padding.
```java
public void seslSetHoverTopPadding(int top)
public int seslGetHoverTopPadding()
```
Set S Pen hover scrolling area bottom padding.
```java
public void seslSetHoverBottomPadding(int bottom)
public int seslGetHoverBottomPadding()
```