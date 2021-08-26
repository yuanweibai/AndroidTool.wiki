##View 的重要属性

###一、clipChildren

`clipChildren` 是 `ViewGroup` 的属性，默认是 `true`，可以在 `xml` 中指定，也可以通过方法设置，如下：

```
    /**
     * By default, children are clipped to their bounds before drawing. This
     * allows view groups to override this behavior for animations, etc.
     *
     * @param clipChildren true to clip children to their bounds,
     *        false otherwise
     * @attr ref android.R.styleable#ViewGroup_clipChildren
     */
    public void setClipChildren(boolean clipChildren) {
        boolean previousValue = (mGroupFlags & FLAG_CLIP_CHILDREN) == FLAG_CLIP_CHILDREN;
        if (clipChildren != previousValue) {
            setBooleanFlag(FLAG_CLIP_CHILDREN, clipChildren);
            for (int i = 0; i < mChildrenCount; ++i) {
                View child = getChildAt(i);
                if (child.mRenderNode != null) {
                    child.mRenderNode.setClipToBounds(clipChildren);
                }
            }
            invalidate(true);
        }
    }
```

注释就是说，`clipChildren` 是 `true` 就会限制子 `View` 的内容不能超过子 `View` 的边界。

**重点：**是对 **子View** 的限制，而不是自己。

**举例：**根 `View` 设置 `clipChildren="false"`

```
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:clipChildren="false">

    <RelativeLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_marginTop="60dp"
        android:background="#009688"
        android:clipChildren="true"
        app:layout_constraintTop_toTopOf="parent">

        <TextView
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="你阿道夫拿到饭卡就"
            android:textColor="#FF0000"
            android:textSize="35sp"
            android:textStyle="bold"
            android:translationY="-20dp" />
    </RelativeLayout>

</androidx.constraintlayout.widget.ConstraintLayout>
```

上述代码，`RelativeLayout` 内有一个 `TextView`，且 `RelativeLayout` 设置 `clipChildren="true"`，且 `TextView` 向上移动 `20dp`，按理说 `TextView` 超出了 `RelativeLayout`；效果如下：

![](images/clipchildren_1.png)

绿色的就是 `RelativeLayout`。

`TextView` 超出 `RelativeLayout`，但是没有被裁掉。这是因为 `RelativeLayout` 裁不裁，是由它的父 `View` 控制的，即上述代码中的 `Constraintlayout` 控制的，而 `ConstraintLayout` 设置 `clipChildren="false"`，因此 `Relativelayout` 不会裁 `TextView`。

那要想 `TextView` 被裁，那我们可以再加一层布局，如下：

```
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:clipChildren="false">

    <RelativeLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_marginTop="60dp"
        android:clipChildren="true"
        app:layout_constraintTop_toTopOf="parent">

        <FrameLayout
            android:layout_width="match_parent"
            android:layout_height="60dp"
            android:background="#009688">

            <TextView
                android:layout_width="match_parent"
                android:layout_height="wrap_content"
                android:text="你阿道夫拿到饭卡就"
                android:textColor="#FF0000"
                android:textSize="35sp"
                android:textStyle="bold"
                android:translationY="-20dp" />
        </FrameLayout>
    </RelativeLayout>
</androidx.constraintlayout.widget.ConstraintLayout>
```

我们加了一层 `FrameLayout`，效果如下：

![](images/clipchildren_2.png)

这就被裁掉了，这是因为 `RelativeLayout` 设置了 `clipChildren="true"`，这就会导致 `FrameLayout` 裁掉超出它边界的部分，即把 `TextView` 裁了。

###二、clipToPadding

`clipToPadding` 是 `ViewGroup` 的属性，默认是 `true`，可以通过 `xml` 指定，也可以通过方法设置，如下：

```
/**
 * Sets whether this ViewGroup will clip its children to its padding and resize (but not
 * clip) any EdgeEffect to the padded region, if padding is present.
 * <p>
 * By default, children are clipped to the padding of their parent
 * ViewGroup. This clipping behavior is only enabled if padding is non-zero.
 *
 * @param clipToPadding true to clip children to the padding of the group, and resize (but
 *        not clip) any EdgeEffect to the padded region. False otherwise.
 * @attr ref android.R.styleable#ViewGroup_clipToPadding
 */
public void setClipToPadding(boolean clipToPadding) {
    if (hasBooleanFlag(FLAG_CLIP_TO_PADDING) != clipToPadding) {
        setBooleanFlag(FLAG_CLIP_TO_PADDING, clipToPadding);
        invalidate(true);
    }
}
```
意思是说，如果 `clipToPadding` 设置成 `true`，则边缘效果就会到 `padding`  处就结束了，如 `RecyclerView` 的滑动效果，设置成 `false`，边缘效果就会忽略 `padding`，在滑动过程中就会在 `padding` 内显示 `item`，但是最后一个 `item` 会显示在 `padding` 上面，即屏幕底部会留出 `padding` 区域；