_de.dlyt.yanndroid.oneui.widget.RelatedCard_

Samsung's "Looking for something else?" Card, you can also find in System Settings.

<img src="images/relatedcard.png" width="300"/>  

```xml
<de.dlyt.yanndroid.oneui.widget.RelatedCard
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    app:title="...">

    <com.google.android.material.textview.MaterialTextView
        style="@style/RelatedButtonStyle"
        android:text="..." />


</de.dlyt.yanndroid.oneui.widget.RelatedCard>
```
You can simply use ```style="@style/RelatedButtonStyle"``` for the child TextViews.

#### Methods
Get/set the title text.
```java
public String getTitle()
public void setTitle(String title)
```