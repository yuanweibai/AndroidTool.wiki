##RecyclerView

###一、RecyclerView的使用

[RecyclerView 使用完全解析](https://blog.csdn.net/lmj623565791/article/details/45059587)

`RecyclerView` 中的各个类的作用：

1. `ItemDecoration`: 控制 `item` 之间的分割线；
2. `LayoutManager`: 控制 `item` 的显示方式；
3. `ItemAnimator`: 控制 `item` 的增删动画；
4. `RecyclerView.Adapter`: 数据适配器。

####1.1 基本使用

```
recyclerView = view.findViewById(R.id.recycler_view);
LinearLayoutManager manager = new LinearLayoutManager(getContext());
recyclerView.setLayoutManager(manager);
recyclerView.setItemAnimator(new DefaultItemAnimator());
recyclerView.addItemDecoration(new ListRecyclerViewDivider());
adapter = new MyRecyclerAdapter();
recyclerView.setAdapter(adapter);
```

`ListView` 只需要设置 `adapter`，而 `RecyclerView` 设置的东西就很多，如上；`RecyclerView` 代表的意义就是 `Recycler View`，就是复用和回收 `View`。

####1.2 ItemDecoration

官方提供了 `RecyclerView.ItemDecoration` 抽象类，用于实现 `item` 之间的分割线。

```
public abstract static class ItemDecoration {
    /**
     * Draw any appropriate decorations into the Canvas supplied to the RecyclerView.
     * Any content drawn by this method will be drawn before the item views are drawn,
     * and will thus appear underneath the views.
     *
     * @param c Canvas to draw into
     * @param parent RecyclerView this ItemDecoration is drawing into
     * @param state The current state of RecyclerView
     */
    public void onDraw(Canvas c, RecyclerView parent, State state) {
        onDraw(c, parent);
    }
   
    /**
     * Draw any appropriate decorations into the Canvas supplied to the RecyclerView.
     * Any content drawn by this method will be drawn after the item views are drawn
     * and will thus appear over the views.
     *
     * @param c Canvas to draw into
     * @param parent RecyclerView this ItemDecoration is drawing into
     * @param state The current state of RecyclerView.
     */
    public void onDrawOver(Canvas c, RecyclerView parent, State state) {
        onDrawOver(c, parent);
    }
    
    /**
     * Retrieve any offsets for the given item. Each field of <code>outRect</code> specifies
     * the number of pixels that the item view should be inset by, similar to padding or margin.
     * The default implementation sets the bounds of outRect to 0 and returns.
     *
     * <p>
     * If this ItemDecoration does not affect the positioning of item views, it should set
     * all four fields of <code>outRect</code> (left, top, right, bottom) to zero
     * before returning.
     *
     * <p>
     * If you need to access Adapter for additional data, you can call
     * {@link RecyclerView#getChildAdapterPosition(View)} to get the adapter position of the
     * View.
     *
     * @param outRect Rect to receive the output.
     * @param view    The child view to decorate
     * @param parent  RecyclerView this ItemDecoration is decorating
     * @param state   The current state of RecyclerView.
     */
    public void getItemOffsets(Rect outRect, View view, RecyclerView parent, State state) {
        getItemOffsets(outRect, ((LayoutParams) view.getLayoutParams()).getViewLayoutPosition(),
                parent);
    }
}
```

主要就是提供了三个方法，如下：

1. `onDraw()`: 可以在 `canvas` 上画一些东西，在绘制 `item` 之前执行；
2. `onDrawOver()`: 可以在 `canvas` 上画一些东西，在绘制 `item` 之后执行；
3. `getItemOffsets()`: 可以通过 `outRect` 为每个 `item` 设置一些偏移量，主要用于绘制分割线，`outRect` 目的是移动 `item` 的位置，漏出背景。

一般情况下，我们只需要重写 `getItemOffsets()` 方法，移动 `item` 的位置，漏出背景就可以了。这也是最简单的方式了。这也可以满足 `item` 有透明圆角的情况。

`onDraw()` 和 `onDrawOver()` 只需要重写一个方法就可以了，此方式就比较麻烦了，得通过该 `RecyclerView` 的 `children` 计算每条分割线的位置，从而绘制分割线。

**重写 `onDraw()` 的例子：**

```
public class DividerItemDecoration extends RecyclerView.ItemDecoration {

    private int dividerSize = ScreenUtils.dp2px(6);
    private Drawable dividerDrawable;
    private int orientation;

    DividerItemDecoration(Context context, int orientation) {
        dividerDrawable = context.getResources().getDrawable(R.drawable.recycler_divider);
        setOrientation(orientation);
    }

    private void setOrientation(int orientation) {
        if (orientation != LinearLayoutManager.HORIZONTAL && orientation != LinearLayoutManager.VERTICAL) {
            throw new IllegalArgumentException("invalid orientation");
        }
        this.orientation = orientation;
    }

    @Override
    public void onDraw(Canvas c, RecyclerView parent, RecyclerView.State state) {
        if (orientation == LinearLayoutManager.VERTICAL) {
            drawVertical(c, parent);
        } else {
            drawHorizontal(c, parent);
        }
    }

    private void drawVertical(Canvas c, RecyclerView parent) {
        final int left = parent.getPaddingLeft();
        final int right = parent.getWidth() - parent.getPaddingRight();

        final int childCount = parent.getChildCount();
        for (int i = 0; i < childCount; i++) {
            final View child = parent.getChildAt(i);
            android.support.v7.widget.RecyclerView v = new android.support.v7.widget.RecyclerView(parent.getContext());
            final RecyclerView.LayoutParams params = (RecyclerView.LayoutParams) child
                    .getLayoutParams();
            final int top = child.getBottom() + params.bottomMargin;
            final int bottom = top + dividerSize;
            dividerDrawable.setBounds(left, top, right, bottom);
            dividerDrawable.draw(c);
        }
    }

    private void drawHorizontal(Canvas c, RecyclerView parent) {
        final int top = parent.getPaddingTop();
        final int bottom = parent.getHeight() - parent.getPaddingBottom();

        final int childCount = parent.getChildCount();
        for (int i = 0; i < childCount; i++) {
            final View child = parent.getChildAt(i);
            final RecyclerView.LayoutParams params = (RecyclerView.LayoutParams) child
                    .getLayoutParams();
            final int left = child.getRight() + params.rightMargin;
            final int right = left + dividerSize;
            dividerDrawable.setBounds(left, top, right, bottom);
            dividerDrawable.draw(c);
        }
    }

    @Override
    public void getItemOffsets(Rect outRect, View view, RecyclerView parent, RecyclerView.State state) {
        int position = parent.getChildAdapterPosition(view);
        int count = parent.getAdapter().getItemCount();
        int lastPosition = count - 1;
        if (position == lastPosition) {
            return;
        }
        if (orientation == LinearLayoutManager.VERTICAL) {
            outRect.set(0, 0, 0, dividerSize);
        } else {
            outRect.set(0, 0, dividerSize, 0);
        }
    }
}
```

**漏出背景的例子：**

```
private static class ListRecyclerViewDivider extends RecyclerView.ItemDecoration {
    @Override
    public void getItemOffsets(Rect outRect, View view, RecyclerView parent, RecyclerView.State state) {
        int position = parent.getChildAdapterPosition(view);
        int count = parent.getAdapter().getItemCount();
        int lastPosition = count - 1;
        if (position == lastPosition) {
            return;
        }
        outRect.bottom = ScreenUtils.dp2px(8);
    }
}
```

**总结：**

1. 很明显，漏出背景的方式更简单。但是会**导致 `item` 这个区域多绘制一层背景。**
2. 如果是 `GridLayoutManager` 或者 `StaggeredGridLayoutManager` 就得通过 `RecyclerView` 获取到对应的 `LayoutManager`，从而获取到列数，从而做出正确的绘制。

####1.3 LayoutManager

`RecyclerView` 的默认 `LayoutManager` 是 `LinearLayoutManager`；`RecyclerView.LayoutManager` 是一个抽象类，系统提供了三个实现类：

1. `LinearLayoutManager`: 线性布局管理器，支持横向和纵向；
2. `GridLayoutManager`: 网格布局管理器，每个格子大小都是一直的；
3. `StaggeredGridLayoutManager`: 瀑布式布局管理器，每个 `item` 的大小可以不一样。

`LinearLayoutManager` 和 `StaggeredGridLayoutManager` 都是直接继承 `RecyclerView.LayoutManager` 的，而 `GridLayoutManager` 是直接继承 `LinearLayoutManager` 的。

**`GridLayoutManager` 占据一行的方法：**

需要通过 `RecyclerView` 获取到 `GridLayoutManager`，如下：

```
RecyclerView.LayoutManager layoutManager = recyclerView.getLayoutManager();
if (layoutManager instanceof GridLayoutManager) {
    ((GridLayoutManager) layoutManager).setSpanSizeLookup(new GridLayoutManager.SpanSizeLookup() {
        @Override
        public int getSpanSize(int position) {
            return BaseItemType.TYPE_LIST_FOOTER == getItemViewType(position) ? ((GridLayoutManager) layoutManager).getSpanCount() : 1;
        }
    });
}
```

**`StaggeredGridLayoutManager` 占据一行的方法：**

通过 `ViewHolder` 获取到 `itemView`，然后再通过 `itemView` 获取到 `StaggeredGridLayoutManager.LayoutParams`，如下：

```
if (holder.getItemViewType() == BaseItemType.TYPE_LIST_FOOTER) {
    ViewGroup.LayoutParams params = holder.getView().getLayoutParams();
    if (params instanceof StaggeredGridLayoutManager.LayoutParams) {
        ((StaggeredGridLayoutManager.LayoutParams) params).setFullSpan(true);
    }
}
```

####1.4 ItemAnimator

系统提供了 `RecyclerView.ItemAnimator` 类来实现 `item` 的动画，系统还提供了一个抽象类 `SimpleItemAnimator` 继承了 `RecyclerView.ItemAnimator`。我们可以继承 `SimpleItemAnimator` 来实现自己的动画。

[GitHub 上已经实现好的动画](https://github.com/gabrielemariotti/RecyclerViewItemAnimators/tree/master/library/src/main/java/it/gmariotti/recyclerview/itemanimator)

####1.5 RecyclerView.Adapter

`RecyclerView.Adapter` 是 `RecyclerView` 的数据来源，增删改就是通过此 `adapter` 来实现的。我们对 `RecyclerView.Adapter` 做一下简单的封装，如下：

```
public abstract class BaseRecyclerViewAdapter extends RecyclerView.Adapter<ViewWrapper> {

    private List<BaseItemData> mItems = new ArrayList<>();

    @Override
    public final ViewWrapper onCreateViewHolder(ViewGroup parent, int viewType) {
        return new ViewWrapper(onCreateItemView(parent, viewType));
    }

    @Override
    public void onBindViewHolder(ViewWrapper holder, int position) {
        BaseItemView view = holder.getView();
        BaseItemData data = getItem(position);
        view.bind(data);
    }

    @Override
    public int getItemViewType(int position) {
        return getItem(position).getType();
    }

    @Override
    public int getItemCount() {
        return mItems.size();
    }

    @Override
    public long getItemId(int position) {
        return position;
    }

    public List<BaseItemData> getItems() {
        return mItems;
    }

    public BaseItemData getItem(int position) {
        return mItems.get(position);
    }

    protected abstract BaseItemView onCreateItemView(ViewGroup parent, int viewType);

    public void update(List<BaseItemData> items) {
        mItems = items;
        notifyDataSetChanged();
    }

    public void update(int position, BaseItemData item) {
        mItems.set(position, item);
        notifyItemChanged(position);
    }

    public void append(BaseItemData item) {
        append(mItems.size(), item);
    }

    public void append(int position, BaseItemData item) {
        mItems.add(position, item);
        notifyItemInserted(position);
    }

    public void append(List<BaseItemData> items) {
        append(mItems.size(), items);
    }

    public void append(int position, List<BaseItemData> items) {
        boolean isNotifyAll = position == mItems.size()
        mItems.addAll(items);
        if(isNotifyAll){
            notifyDataSetChanged()
        }else{
            notifyItemRangeChanged(position, items.size());
        }
    }

    public void remove(int position) {
        mItems.remove(position);
        notifyItemRemoved(position);
        notifyItemRangeChanged(position, mItems.size());
    }

    public void clear() {
        mItems.clear();
        notifyDataSetChanged();
    }
}

public class ViewWrapper extends RecyclerView.ViewHolder {

    private BaseItemView mView;

    public ViewWrapper(BaseItemView itemView) {
        super(itemView);
        this.mView = itemView;
    }

    public BaseItemView getView() {
        return mView;
    }

    public interface Binder {
        void bind(BaseItemData data);
    }
}

public abstract class BaseItemView extends RelativeLayout implements ViewWrapper.Binder {

    protected BaseItemData mData;

    public BaseItemView(Context context) {
        this(context, null);
    }

    public BaseItemView(Context context, AttributeSet attrs) {
        this(context, attrs, 0);
    }

    public BaseItemView(Context context, AttributeSet attrs, int defStyleAttr) {
        super(context, attrs, defStyleAttr);
    }

    @Override
    public void bind(BaseItemData data) {
        if (data != null && data.getData() != null) {
            mData = data;
            refreshUI();
        }
    }

    protected abstract void refreshUI();
}

public class BaseItemData<T> {
    private T mData;
    private int mType;

    public BaseItemData(T data, int type) {
        mData = data;
        mType = type;
    }

    public T getData() {
        return mData;
    }

    public int getType() {
        return mType;
    }
}
```

更新数据时，如下：

```
List<BaseItemData> items = new ArrayList<>();
for (WalletHistoryBean.DataBean.RewardListBean rewardItem : walletHistoryBean.getData().getReward_list()) {
    items.add(new BaseItemData(rewardItem, BaseItemType.TYPE_LIST_NORMAL));
}
recyclerAdapter.append(items);
```

**备注：**

`notifyItemRangeChanged()` 此方法要注意，当在最后一个元素后添加新的元素时，必须使用 `notifyDataSetChanged()` 来刷新，否则新的元素并不会显示出来；`notifyItemRangeChanged()` 只适合在**中间**插入的时候更新，必须是中间，即新的元素必须在最后一个元素以内。

`BaseItemType` 用于判断创建哪种 `View`，因为在一个 `RecyclerView` 中可能存在多种 `View` 的 `item`。

`Adapter` 也是可以监听到各种 `notify` 操作，**利用 `Adapter#registerAdapterDataObserver()` 方法，**如下：

```
recyclerAdapter.registerAdapterDataObserver(new RecyclerView.AdapterDataObserver() {
    @Override
    public void onChanged() {
        super.onChanged();
    }
    @Override
    public void onItemRangeChanged(int positionStart, int itemCount) {
        super.onItemRangeChanged(positionStart, itemCount);
    }
    @Override
    public void onItemRangeChanged(int positionStart, int itemCount, @Nullable Object payload) {
        super.onItemRangeChanged(positionStart, itemCount, payload);
    }
    @Override
    public void onItemRangeInserted(int positionStart, int itemCount) {
        super.onItemRangeInserted(positionStart, itemCount);
    }
    @Override
    public void onItemRangeRemoved(int positionStart, int itemCount) {
        super.onItemRangeRemoved(positionStart, itemCount);
    }
    @Override
    public void onItemRangeMoved(int fromPosition, int toPosition, int itemCount) {
        super.onItemRangeMoved(fromPosition, toPosition, itemCount);
    }
});
```

###二、RecyclerView 的复用与回收

[基于场景分析 RecyclerView 的复用与回收机制](https://www.cnblogs.com/dasusu/p/7746946.html)

`RecyclerView` 的复用与回收是通过 `Recycler` 来管理的。

`Recycler` 是通过一下成员变量来保存 `ViewHolder` 的:

1. `mAttachedScrap`: 被 `notify` 系列方法（`notifyItemRangChanged()` 和 `notifyDataSetChanged()` 方法除外）移除的 `item` 会保存在此变量中（网上是这样说的）；
2. `mChangedScrap`: 被 `notifyItemRangChanged()` 移除的 `item` 会保存在此变量中（网上是这样说的）；
3. `mCachedViews`: 默认最大 `size` 是 `2`，回收时发现已经有两个了，就会把下标是 `0` 的 `ViewHolder` 移出，并添加到 `mRecyclerPool` 中；
4. `mRecyclerPool`: 添加到 `RecycledViewPool` 中的 `ViewHolder` 都是先调用了 `ViewHolder#resetInternal()` 之后才添加到 `RecycledViewPool` 中的，即从 `RecycledViewPool` 中取出的 `ViewHolder` 必然会走 `Adapter#onBindViewHolder()` 方法；
5. `mViewCacheExtension`: 扩展用的，一般情况下是没有这个缓存的，除非自己写一个。

**ChildHelper**

这是单独的一个类，跟 `RecyclerView` 的复用也是有关系的。

**其他：**

跟 `ItemAnimator` 有关的 `item` 会保存在 `mAttachedScrap` 和 `mChangedScrap` 中。

####2.1 复用

复用的时候是根据两种方式取的：

1. `position`: `item` 的位置；只有等于该 `position` 才会被复用；
2. `id`: 是通过 `Adapter#getItemId(int position)` 获取的，此方法默认是返回 `NO_ID`，一般需要重写 `getItemId(int position)` 方法，且一般情况下就直接返回 `position`；只有等于该 `Id` 才会被复用。

**入口：**

> Recycler#getViewForPosition() -> Recycler#tryGetViewHolderForPositionByDeadline()

主要是查看 `tryGetViewHolderForPositionByDeadline()` 方法，把此方法分割开解释，如下：

**1. 第一段：**

```
if (position < 0 || position >= mState.getItemCount()) {
    throw new IndexOutOfBoundsException("Invalid item position " + position
            + "(" + position + "). Item count:" + mState.getItemCount()
            + exceptionLabel());
}
```
此部分代码主要是判断当前 `position` 是否在 `item` 的范围之外，如果是，则抛出异常。

**2. 第二段：**

```
// 0) If there is a changed scrap, try to find from there
if (mState.isPreLayout()) {
    holder = getChangedScrapViewForPosition(position);
    fromScrapOrHiddenOrCache = holder != null;
}
```

`getChangeScrapViewForPosition()` 方法是从 `mChangeScrap` 中取，先通过 `position` 查找，在找不到的情况下，才会根据 `Id` 取查找。

**3. 第三段：**

```
// 1) Find by position from scrap/hidden list/cache
if (holder == null) {
    holder = getScrapOrHiddenOrCachedHolderForPosition(position, dryRun);
    if (holder != null) {
        if (!validateViewHolderForOffsetPosition(holder)) {
            // recycle holder (and unscrap if relevant) since it can't be used
            if (!dryRun) {
                // we would like to recycle this but need to make sure it is not used by
                // animation logic etc.
                holder.addFlags(ViewHolder.FLAG_INVALID);
                if (holder.isScrap()) {
                    removeDetachedView(holder.itemView, false);
                    holder.unScrap();
                } else if (holder.wasReturnedFromScrap()) {
                    holder.clearReturnedFromScrapFlag();
                }
                recycleViewHolderInternal(holder);
            }
            holder = null;
        } else {
            fromScrapOrHiddenOrCache = true;
        }
    }
}
```

`getScrapOrHiddenOrCachedHolderForPosition()` 此方法只通过 `position` 查找，且分三步走：

1. 先从 `mAttachedScrap` 中查找 `position` 相等的 `ViewHolder`；
2. 第一步没有找到，就通过 `ChildHelper#findHiddenNonRemovedView()` 方法查找 `position` 相等，没有被移除，有效的 `View` ，再通过 `View` 的 `LayoutParams`获取到 `ViewHolder`；
3. 第二步没有找到，就从 `mCachedViews` 中查找 `position` 相等，且有效的 `ViewHolder`。

当找到 `ViewHolder` 后，还会通过 `validateViewHolderForOffsetPosition()` 方法检测 `ViewHolder` 的合法性：是否被 `removed`、是否超出 `Adapter` 个数范围、是否是相同类型等。

**4. 第四段：**

```
 if (mAdapter.hasStableIds()) {
     holder = getScrapOrCachedViewForId(mAdapter.getItemId(offsetPosition),
             type, dryRun);
     if (holder != null) {
         // update position
         holder.mPosition = offsetPosition;
         fromScrapOrHiddenOrCache = true;
     }
 }
```

`getScrapOrCachedViewForId()` 此方法是通过 `Id` 的方式查找的，先从 `mAttachedScrap` 中查找，如果没有找到，则从 `mCachedViews` 中查找。

猜测 `mAdapter.hasStableIds()` 一般是 `false`，因为只有调用 `Adapter#setHasStableIds(true)` 之后才会是 `true`，然而没有找到调用此方法的地方。**因此这部分代码一般走不到。**

**5. 第五段：**

```
if (holder == null && mViewCacheExtension != null) {
    // We are NOT sending the offsetPosition because LayoutManager does not
    // know it.
    final View view = mViewCacheExtension
            .getViewForPositionAndType(this, position, type);
    if (view != null) {
        holder = getChildViewHolder(view);
        if (holder == null) {
            throw new IllegalArgumentException("getViewForPositionAndType returned"
                    + " a view which does not have a ViewHolder"
                    + exceptionLabel());
        } else if (holder.shouldIgnore()) {
            throw new IllegalArgumentException("getViewForPositionAndType returned"
                    + " a view that is ignored. You must call stopIgnoring before"
                    + " returning this view." + exceptionLabel());
        }
    }
}
```

`mViewCacheExtension` 是通过 `RecyclerView#setViewCacheExtension()` 方法赋值的，`ViewCacheExtension` 是一个抽象类，是提供给开发者额外扩展的，一般情况下为空。**因此这部分代码一般不会走到。**

**6. 第六段：**

```
if (holder == null) { // fallback to pool
    if (DEBUG) {
        Log.d(TAG, "tryGetViewHolderForPositionByDeadline("
                + position + ") fetching from shared pool");
    }
    holder = getRecycledViewPool().getRecycledView(type);
    if (holder != null) {
        holder.resetInternal();
        if (FORCE_INVALIDATE_DISPLAY_LIST) {
            invalidateDisplayListInt(holder);
        }
    }
}
```

此方法是通过 `mRecyclerPool` 对象获取 `ViewHolder` 的。

此方法获取到的 `ViewHolder` 会调用 `ViewHolder#resetInternal()` 方法，重置此 `ViewHolder` 的一些状态信息，**因此通过此方式获取的 `ViewHolder`，必定会走 `onBindViewHolder()` 方法。**

**7. 第七段：**

```
if (holder == null) {
    long start = getNanoTime();
    if (deadlineNs != FOREVER_NS
            && !mRecyclerPool.willCreateInTime(type, start, deadlineNs)) {
        // abort - we have a deadline we can't meet
        return null;
    }
    holder = mAdapter.createViewHolder(RecyclerView.this, type);
    if (ALLOW_THREAD_GAP_WORK) {
        // only bother finding nested RV if prefetching
        RecyclerView innerView = findNestedRecyclerView(holder.itemView);
        if (innerView != null) {
            holder.mNestedRecyclerView = new WeakReference<>(innerView);
        }
    }
    long end = getNanoTime();
    mRecyclerPool.factorInCreateTime(type, end - start);
    if (DEBUG) {
        Log.d(TAG, "tryGetViewHolderForPositionByDeadline created new ViewHolder");
    }
}
```

此部分是通过 `Adapter#createViewHolder()` 方法创建一个新的 `ViewHolder`，而不是复用。此方法会走到 `Adapter#onCreateViewHolder()` 方法。

**通过此方式创建的 `ViewHolder` 必定会走 `Adapter#onBindViewHolder()` 方法。**

**8. 第八段：**

```
if (mState.isPreLayout() && holder.isBound()) {
    // do not update unless we absolutely have to.
    holder.mPreLayoutPosition = position;
} else if (!holder.isBound() || holder.needsUpdate() || holder.isInvalid()) {
    if (DEBUG && holder.isRemoved()) {
        throw new IllegalStateException("Removed holder should be bound and it should"
                + " come here only in pre-layout. Holder: " + holder
                + exceptionLabel());
    }
    final int offsetPosition = mAdapterHelper.findPositionOffset(position);
    bound = tryBindViewHolderByDeadline(holder, offsetPosition, position, deadlineNs);
}
```

从上述代码中可以看到只有在 `!holder.isBound()`、`holder.needsUpdate()` 或者 `holder.isInvalid()` 情况下才有可能走 `Adapter#onBindViewHolder()` 方法。


####2.2 回收

`RecyclerView` 中 `item` 的回收场景有很多，常见的就是滑动，把移出屏幕的 `item` 回收。此场景的回收入口是 `Recycler#recycleView()` 方法，如下：

```
public void recycleView(View view) {
    // This public recycle method tries to make view recycle-able since layout manager
    // intended to recycle this view (e.g. even if it is in scrap or change cache)
    ViewHolder holder = getChildViewHolderInt(view);
    if (holder.isTmpDetached()) {
        removeDetachedView(view, false);
    }
    if (holder.isScrap()) {
        holder.unScrap();
    } else if (holder.wasReturnedFromScrap()) {
        holder.clearReturnedFromScrapFlag();
    }
    recycleViewHolderInternal(holder);
}
```
主要逻辑是在 `recycleViewHolderInternal()` 方法中，主要代码如下：

```
if (forceRecycle || holder.isRecyclable()) { // 回收条件
    if (mViewCacheMax > 0
            && !holder.hasAnyOfTheFlags(ViewHolder.FLAG_INVALID
            | ViewHolder.FLAG_REMOVED
            | ViewHolder.FLAG_UPDATE
            | ViewHolder.FLAG_ADAPTER_POSITION_UNKNOWN)) {
        // Retire oldest cached view
        int cachedViewSize = mCachedViews.size();
        if (cachedViewSize >= mViewCacheMax && cachedViewSize > 0) {
            recycleCachedViewAt(0);
            cachedViewSize--;
        }
        int targetCacheIndex = cachedViewSize;
        if (ALLOW_THREAD_GAP_WORK
                && cachedViewSize > 0
                && !mPrefetchRegistry.lastPrefetchIncludedPosition(holder.mPosition)) {
            // when adding the view, skip past most recently prefetched views
            int cacheIndex = cachedViewSize - 1;
            while (cacheIndex >= 0) {
                int cachedPos = mCachedViews.get(cacheIndex).mPosition;
                if (!mPrefetchRegistry.lastPrefetchIncludedPosition(cachedPos)) {
                    break;
                }
                cacheIndex--;
            }
            targetCacheIndex = cacheIndex + 1;
        }
        mCachedViews.add(targetCacheIndex, holder);
        cached = true;
    }
    if (!cached) {
        addViewHolderToRecycledViewPool(holder, true);
        recycled = true;
    }
}
```

如果可以回收此 `ViewHolder` 的话，首先检查 `mCachedViews` 的 `size` 是否达到了上限（一般为2），如果是，则就会把下标是 `0` 的 `ViewHolder` 移出，并添加到 `mRecyclerPool` 中；然后把要回收的 `ViewHolder` 存放在 `mCachedViews` 中。

在 `recycleCachedViewAt()` 方法中会调用 `addViewHolderToRecycledViewPool()` 方法，此方法的目的就是把 `ViewHolder` 存放在 `RecycledViewPool` 中，如下：

```
void addViewHolderToRecycledViewPool(ViewHolder holder, boolean dispatchRecycled) {
    clearNestedRecyclerViewIfNotNested(holder);
    if (holder.hasAnyOfTheFlags(ViewHolder.FLAG_SET_A11Y_ITEM_DELEGATE)) {
        holder.setFlags(0, ViewHolder.FLAG_SET_A11Y_ITEM_DELEGATE);
        ViewCompat.setAccessibilityDelegate(holder.itemView, null);
    }
    if (dispatchRecycled) {
        dispatchViewRecycled(holder);
    }
    holder.mOwnerRecyclerView = null;
    getRecycledViewPool().putRecycledView(holder);
}
```

`dispatchRecycled` 只有在跟预取的情况下，才会是 `false`，所以一般情况下是 `true`。

当 `dispatchRecycled` 是 `true` 的情况下，会调用 `dispatchViewRecycled()` 方法，该方法的目的就是调用 `onViewRecycled()` 的方法，如下：

```
void dispatchViewRecycled(ViewHolder holder) {
    if (mRecyclerListener != null) {
        mRecyclerListener.onViewRecycled(holder);
    }
    if (mAdapter != null) {
        mAdapter.onViewRecycled(holder);
    }
    if (mState != null) {
        mViewInfoStore.removeViewHolder(holder);
    }
    if (DEBUG) Log.d(TAG, "dispatchViewRecycled: " + holder);
}
```
**由此可知，只有当 `ViewHolder` 被回收到 `RecycledViewPool` 中的时候，才有可能调用 `onViewRecycled()` 方法。**

####2.3 总结

**什么情况下不会走 `Adapter#onBindViewHolder()` 方法：**

1. 从 `mCachedViews` 中复用的 `ViewHolder`；

我们可以通过 `RecyclerView#setItemViewCacheSize(int size)` 方法控制 `mCachedViews` 的大小，如果 `size` 是 `0` 的话，`mCacchedViews` 就不会存放 `ViewHolder` 了，则就不会存在 `item` 离开屏幕而不调用 `Adapter#onBindViewHolder()` 方法的情况了。

**什么情况下必然走 `Adapter#onBindViewHolder()` 方法：**

1. 新创建的 `ViewHolder`，即通过 `Adapter#onCreateViewHolder()` 方法创建的 `ViewHolder`；
2. 从 `RecycledViewPool` 中复用的 `ViewHolder`。

**在滑动场景下的复用与回收总结：**

主要涉及到的两个变量是 `mCachedViews` 和 `RecycledViewPool`。

`mCachedViews` 的优先级高于 `RecycledViewPool`，回收时，最新的 `ViewHolder` 都是往 `mCachedViews` 中存放，如果 `mCachedViews` 满了，那就移出一个扔到 `RecycledViewPool` 中，空出来的位置来存放最新的 `ViewHolder`。

复用时，先到 `mCachedViews` 中找 `ViewHolder`，但需要各种匹配条件，概括一下就是**只有原来位置的 `ViewHolder` 可以被复用。**如果 `mCachedViews` 中没有，就去 `RecycledViewPool` 中找。

`mCachedViews` 一般最多可存放两个，因此就是刚刚移出屏幕的两个 `item`，此时再次滑回来，就会从 `mCachedViews` 中找到，且复用，且不会调用 `Adapter#onBindViewHolder()` 方法。

`RecycledViewPool` 中取出的 `ViewHolder` 都是全新的 `ViewHolder`，只要 `type` 是一样的，就可以复用，重新走 `Adapter#onBindViewHolder()` 方法。

**验证：**

`LayoutManager` 是 `LinearLayoutManager`。

1. 把第一、第二个 `item` 滑出屏幕，再滑回来，此时并不会调用 `Adapter#onBindViewHolder()` 方法。

2. 把第一、第二、第三个 `item` 滑出屏幕，再滑回来，此时第二、第三个 `item` 不会调用 `Adapter#onBindViewHolder()` 方法，但是第一个 `item` 会调用 `Adapter#onBindViewHolder()` 方法。

####2.4 ViewHolder 的回收监听

**监听方式：**

1. 重写 `Adapter` 的 `onViewRecycled()` 方法；
2. 给 `RecyclerView` 设置监听，如下：

```
recyclerView.setRecyclerListener(new RecyclerView.RecyclerListener() {
    @Override
    public void onViewRecycled(RecyclerView.ViewHolder holder) {
    }
});
```

此回调并不是每次 `ViewHolder` 回收的时候都会调用；只有是回收到 `RecycledViewPool` 中，且不是跟**【预取】** 有关系的，才会监听到 `ViewHolder` 的回收。

**滑动场景下：**

在滑动场景下，当第三个 `item` 滑出屏幕后，第一个 `item` 就会被回收到 `RecycledViewPool` 中，并调用 `onViewRecycled()` 方法。以此类推。

###三、RecyclerView的优化

[看完感觉我RecyclerView白学了](https://mp.weixin.qq.com/s/Qey-3JDdKYG04mo9WeBZ2g)

`RecyclerView` 的优化分为两部分，`RecyclerView` 自带的系统优化和通过代码实现的手动优化。

####3.1 RecyclerView 自带的系统优化

####3.1.1 预取功能

在 `RecyclerView` 版本 >=25，就自带该功能，默认是开启的状态。

**开启或关闭的方式：**都是通过 `LayoutManager` 控制的

1. `GridLayoutManager` 和 `LinearLayoutManager` 通过 `setInitialPrefetchItemCount(int itemCount)` 方法来开启，`itemCount` 等于 `0`，则关闭，否则开启，默认值是 `2`；
2. `StaggeredGridLayoutManager` 是通过 `setItemPrefetchEnabled(boolean enabled)` 来设置的，此方法是父类 `RecyclerView.LayoutManager` 中定义的方法。

预取功能其实就是在下一帧到来之前提前处理好数据，然后将得到的 `ViewHolder` 缓存起来，等到真正用的时候就直接从缓存中取即可。

跟预取功能有关的代码是 `GapWorker`，在 `RecyclerView#onTouchEvent()` 的 `ACTION_MOVE` 的时候，就会利用 `GapWorker` 尝试去预取。

####3.1.2 RecyclerView的缓存机制

在上述的 `RecyclerView` 的复用与回收中已经写的很清楚了，这里补充一下。

主要用到的是 `mCachedViews` 和 `RecycledViewPool` 这两个。

`mCachedViews` 的优先级高于 `RecycledViewPool`。

从 `mCachedViews` 中获取的 `ViewHolder` 是不会调用 `Adapter#onBindViewHolder()` 方法的，不过我们可以设置 `mCachedViews` 的 `size` 来禁止此缓存，当然我们也可以扩大此缓存；如下：

```
recyclerView.setItemViewCacheSize(0);
```

`RecycledViewPool` 可以使用系统提供的，我们也可以继承 `RecyclerView.RecycledViewPool` 自定义一个，并通过 `RecyclerView#setRecycledViewPool()` 方法设置给 `RecyclerView`。

当然我们也可以改变 `RecycledViewPool` 的大小，默认大小是 `5`；如下：

```
//viewType 就是对应 `item` 的类型，max 就是对应类型的缓存大小
recyclerView.getRecycledViewPool().setMaxRecycledViews(int viewType, int max);
```

####3.2 我们可以做的优化

####3.2.1 降低 `item` 的布局层级

有效的利用 `ConstraintLayout` 布局，以及布局标签 `merge`等。尽可能将层级降到最少。

####3.2.2 去除冗余的 click 事件

一般情况下是在 `Adapter#onBindViewHolder()` 方法中添加 `click` 事件的，当 `RecyclerView` 快速滑动的时候，几乎每个一个 `item`，`Adapter#onBindViewHolder()` 方法就会调用一次，当设置 `click` 事件时，必然会有内部类产生，此时每执行一次 `Adapter#onBindViewHolder()` 方法就是创建一个 `click` 相关的内部类对象，这样就会创建很多对象，此时很容易导致 `GC`，从而影响性能。

**因此设置 `click` 事件不要放在 `Adapter#onBindViewHolder()` 中，在 `Adapter#onCreateViewHolder()` 的时候，即`itemView` 被创建的时候，就可以设置 `click` 事件。**

还有一种方法就是利用 `RecyclerView#addOnItemTouchListener()` 方法，如下：

```
recyclerView.addOnItemTouchListener(new RecyclerView.OnItemTouchListener() {
    @Override
    public boolean onInterceptTouchEvent(RecyclerView rv, MotionEvent e) {
        return false;
    }
    @Override
    public void onTouchEvent(RecyclerView rv, MotionEvent e) {
        if (e.getAction() != MotionEvent.ACTION_UP) {
            return;
        }
        View child = rv.findChildViewUnder(e.getX(), e.getY());
        RecyclerView.ViewHolder holder = rv.getChildViewHolder(child);
        int position = holder.getAdapterPosition();
        //todo 处理点击事件
    }
    @Override
    public void onRequestDisallowInterceptTouchEvent(boolean disallowIntercept) {
    }
});
```

在 	`onTouchEvent()` 方法可以处理点击事件，对应的 `View`、`ViewHolder`、`position` 都已获得。

####3.2.3 手动设置缓存大小

1. 通过 `RecyclerView#setItemViewCacheSize(int size)` 方法设置 `mCachedViews` 的大小；
2. 通过 `RecyclerView#getRecycledViewPool()#setMaxRecycledViews(int viewType, int max)` 方法设置 `RecycledViewPool` 的大小。

####3.2.4 setHasFixedSize

此方案仅适用于 `RecyclerView` 的大小还不满一屏的情况下。

`RecyclerView#setHasFixedSize()` 方法，目的是是否固定 `RecyclerView` 的大小，从而减少 `RecyclerView` 的测量次数，以提供性能。

当 `RecyclerView` 是一个垂直布局时，且 `height` 属性是 `wrap_content`，此时通过 `Adapter#notify...` 方法添加或者删除 `item` 时，如果没有设置 `setHasFixedSize()`，则 `RecyclerView` 的高度会改变，即会再次测量 `RecyclerView`；如果 `setHasFixedSize(true)`，则 `RecyclerView` 就不会测量了，前后高度一样。

####3.2.5 RecyclerView#swapAdapter()

```
/**
 * Swaps the current adapter with the provided one. It is similar to
 * {@link #setAdapter(Adapter)} but assumes existing adapter and the new adapter uses the same
 * {@link ViewHolder} and does not clear the RecycledViewPool.
 * <p>
 * Note that it still calls onAdapterChanged callbacks.
 *
 * @param adapter The new adapter to set, or null to set no adapter.
 * @param removeAndRecycleExistingViews If set to true, RecyclerView will recycle all existing
 *                                      Views. If adapters have stable ids and/or you want to
 *                                      animate the disappearing views, you may prefer to set
 *                                      this to false.
 * @see #setAdapter(Adapter)
 */
public void swapAdapter(Adapter adapter, boolean removeAndRecycleExistingViews) {
    // bail out if layout is frozen
    setLayoutFrozen(false);
    setAdapterInternal(adapter, true, removeAndRecycleExistingViews);
    processDataSetCompletelyChanged(true);
    requestLayout();
}
```

`swapAdapter()` 与 `setAdapter()` 相比，`swapAdapter()` 会控制要不要清空当前已经缓存的 `ViewHolder`，而 `serAdapter()` 则是直接清空。

`swapAdapter()` 只有在数据源很相似的情况下才起作用。

一般没有什么用，很少用到。

####3.2.6 ViewHolder#getAdapterPosition() 和 ViewHolder#getLayoutPosition()

此二者都是为了获得 `holder` 对应的 `position` 位置的，但是 `getAdapterPosition()` 则更及时，而 `getLayoutPosition()` 则需要下一帧才能获取到正确的值。

**猜测：**当更新数据后，`getLayoutPosition()` 需要等到 `View` 重新绘制后，才能得到正确的值，而 `getAdapterPosition()` 不需要等待。

所以一般使用 `getAdapterPosition()` 就肯定没错了。但是 `getAdapterPosition()` 可能会返回 `-1`，需要保护一下。

###四、RecyclerView 嵌套

####4.1 相同方向的两个 RecyclerView 嵌套

没有必要搞两个相同方向的 RecyclerView，用一个也能实现需求。

####4.2 不同方向的两个 `RecyclerView` 嵌套

不同方向的两个 `RecyclerView` 嵌套时，并不会发生滑动冲突，也不需要特殊处理。

内层的 `RecyclerView` 作为外层 `RecyclerView` 的 `item` 就可以了。

####4.3 遇到的问题

```
public class ListNestItemView extends BaseItemView {

    private RecyclerView recyclerView;
    private MyRecyclerAdapter recyclerAdapter;
    private LinearLayoutManager linearLayoutManager;

    private Parcelable parcelable;

    private int size;

    public ListNestItemView(Context context) {
        super(context);

        LayoutInflater.from(context).inflate(R.layout.list_nest_item_layout, this);

        initView();
    }

    private void initView() {

        recyclerView = findViewById(R.id.nest_recycler_view);

        linearLayoutManager = new LinearLayoutManager(getContext(), LinearLayoutManager.HORIZONTAL, false);
        recyclerView.setLayoutManager(linearLayoutManager);

        recyclerAdapter = new MyRecyclerAdapter();
        recyclerView.setAdapter(recyclerAdapter);

    }

    @Override
    protected void refreshUI() {

        if (mData == null || mData.getData() == null) {
            return;
        }

        size = (int) mData.getData();

        recyclerAdapter.update(getTestData(size));

        restoreInstanceState();
    }

    private List<BaseItemData> getTestData(int size) {
        List<BaseItemData> dataList = new ArrayList<>();
        for (int i = 0; i < size; i++) {
            dataList.add(new BaseItemData("nest - " + i, BaseItemType.TYPE_LIST_IMAGE));
        }
        return dataList;
    }

    @Override
    public void onViewRemoved(View child) {
        super.onViewRemoved(child);
    }

    public void saveInstanceState() {
        parcelable = linearLayoutManager.onSaveInstanceState();
    }

    private void restoreInstanceState() {
        if (parcelable != null) {
            linearLayoutManager.onRestoreInstanceState(parcelable);
        }
    }

}
```

该 `View` 就是嵌套在外层 `RecyclerView` 中的内层 `RecyclerView`。

**位置问题：**

当内层 `RecyclerView` 滑出屏幕后，被回收后，再次滑回来时，内层 `RecyclerView` 的内容又从 `item-0` 开始了，并没有恢复上次滑出时的位置。

**解决方案：**

`LayoutManager` 提供了 `onSaveInstanceState()` 和 `onRestoreInstanceState()` 方法， 这两个方法会在 `RecyclerView` 中对应的 `onSaveInstanceState()` 和 `onRestoreInstanceState()` 方法中调用，我们也可以主动调用。

`onSaveInstanceState()` 方法已经把位置等相关信息的逻辑写好了，我们只需要在该 `ViewHolder` 被回收的时候调用该方法，获取 `Parcelable` 对象，然后保存在内存中；然后在滑回来的时候，即 `Adapter#onBindViewHolder()` 中适到的时机调用 `onRestoreInstanceState()` 方法即可。如下：

**在 `Adapter#onViewRecycled()` 方法中调用 `onSaveInstanceState()` 方法：**

```
@Override
public void onViewRecycled(@NonNull ViewWrapper<BaseItemData, BaseItemView> holder) {
    if (holder.getItemViewType() == BaseItemType.TYPE_LIST_NEST) {
        ((ListNestItemView) holder.getView()).saveInstanceState();
    }
}
```

先是判断类型，然后获取到对应的 `View`，然后再通过该 `View` 调用其 `RecyclerView` 中的 `LayoutManager` 的 `onSaveInstanceState()` 方法。详细可看上述 `ListNestItemView`。

调用 `onSaveInstanceState()` 方法的作用就是获取到 `Parcelable` 对象，并保存在内存中，便于之后恢复状态信息。

**在 `Adapter#onBindViewHolder()` 方法中调用 `onRestoreInstanceState()` 方法：**

在上述例子上，是在 `ListNestItemView#refreshUI()` 方法中调用的，其实 `refreshUI()` 方法就是在 `Adapter#onBindViewHolder()` 方法中调用的。**此时也可以根据一些条件，看是否需要恢复。**

###五、RecyclerView 下拉刷新与加载更多

####5.1 利用 SwipeRefreshLayout 实现下拉刷新

**1. 在布局文件中，添加 `SwipeRefreshLayout`:**

```
<android.support.v4.widget.SwipeRefreshLayout
    android:id="@+id/swipe_refresh_layout"
    android:layout_width="match_parent"
    android:layout_height="match_parent">
    
    <android.support.v7.widget.RecyclerView
        android:id="@+id/recycler_view"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:background="#a6a6a6"
        android:overScrollMode="never" />
        
</android.support.v4.widget.SwipeRefreshLayout>
```

**2. 设置 SwipeRefreshLayout 属性：**

```
swipeRefreshLayout = view.findViewById(R.id.swipe_refresh_layout);

//1. 设置圈圈的偏移量，从哪儿移动到哪儿，是否需要缩放
swipeRefreshLayout.setProgressViewOffset(true, ScreenUtils.dp2px(10), ScreenUtils.dp2px(60));

//2. 设置开始刷新的偏移量
swipeRefreshLayout.setDistanceToTriggerSync(ScreenUtils.dp2px(30));

//3. 设置圈圈的大小，有两种：LARGE 和 DEFAULT
swipeRefreshLayout.setSize(SwipeRefreshLayout.LARGE);

//4. 设置圈圈的颜色，是按顺序的，可以循环变换，个数似乎是没有限制，请求很快的话，设置太多的颜色是没有必要的
swipeRefreshLayout.setColorSchemeResources(
        R.color.red,
        R.color.blue,
        R.color.gray,
        R.color.yellow,
        R.color.green
);

//5. 设置圈圈的背景颜色
swipeRefreshLayout.setProgressBackgroundColorSchemeResource(R.color.black);

//6. 监听刷新动作
swipeRefreshLayout.setOnRefreshListener(new SwipeRefreshLayout.OnRefreshListener() {
    @Override
    public void onRefresh() {
        Log.e("rango", "refresh ....");
        Worker.postMain(new Runnable() {
            @Override
            public void run() {
            
                //7. 取消刷新圈圈
                swipeRefreshLayout.setRefreshing(false);
            }
        },5000);
    }
});
```

如上述注释，有 7 个关键方法。

官方提供的 `SwipeRefreshLayout` 只提供了一种样式（转圈圈），所以在特殊情况下，不能满足需求，因此需要自定义下拉刷新。

####5.2 自定义下拉刷新


```
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical">

    <rango.tool.androidtool.list.RecyclerHeaderView
        android:id="@+id/header_view"
        android:layout_width="match_parent"
        android:layout_height="wrap_content" />

    <android.support.v7.widget.RecyclerView
        android:id="@+id/recycler_view"
        android:layout_width="match_parent"
        android:overScrollMode="never"
        android:layout_height="0dp"
        android:layout_weight="1" />
</LinearLayout>
```

**实现原理：**

如上所示，外层 `LinearLayout` 有两个子 `View`: `RecyclerHeaderView` 和 `RecyclerView`；

`RecylerViewHeaderView` 是自定义的 `View`，如下：

```
public class RecyclerHeaderView extends FrameLayout {

    private HeaderView headerView;

    public RecyclerHeaderView(@NonNull Context context) {
        this(context, null);
    }

    public RecyclerHeaderView(@NonNull Context context, @Nullable AttributeSet attrs) {
        this(context, attrs, 0);
    }

    public RecyclerHeaderView(@NonNull Context context, @Nullable AttributeSet attrs, int defStyleAttr) {
        super(context, attrs, defStyleAttr);
    }

    public void setHeaderView(HeaderView headerView) {
        this.headerView = headerView;
    }

    public void onPullToRefresh() {
        if (headerView != null) {
            headerView.setMsgText("下拉刷新");
        }
    }

    public void onReleaseToRefresh() {
        if (headerView != null) {
            headerView.setMsgText("释放刷新");
        }
    }

    public void onRefreshing() {
        if (headerView != null) {
            headerView.setMsgText("正在刷新");
        }
    }

    public void onRefreshed() {
        if (headerView != null) {
            headerView.setMsgText("刷新完成");
        }
    }
}
```
主要是根据不同的刷新状态来更新UI。

然后再自定义一个 `RefreshRecyclerView`，继承 `LinearLayout`，在此 `RefreshRecyclerView` 中加载上述 `xml` 文件。在 `RefreshRecyclerView` 中拦截事件，从而控制 `RecyclerHeaderView` 的 `topMargin` 来实现下拉刷新功能。

**拦截事件的条件：**

1. 第一个 `item` 完全显示；
2. 向下滑动；
3. 此时没有刷新。

**`RefreshRecyclerView` 如下：**

```
public class RefreshRecyclerView extends LinearLayout {

    private static final int DEFAULT_POSITION_BACK = 3;

    private RecyclerHeaderView headerView;
    private RecyclerView recyclerView;
    private MyRecyclerAdapter recyclerAdapter;
    private RecyclerView.LayoutManager layoutManager;

    private int headerViewHeight;
    private ValueAnimator currentRunningAnimator;

    private float downY;

    private RefreshStatus refreshStatus = RefreshStatus.NONE;

    private int distanceToRefresh;
    private int positionBackToLoadMore = DEFAULT_POSITION_BACK;

    private boolean isLoadingMore = false;

    private OnRefreshListener onRefreshListener;

    public RefreshRecyclerView(Context context) {
        this(context, null);
    }

    public RefreshRecyclerView(Context context, @Nullable AttributeSet attrs) {
        this(context, attrs, 0);
    }

    public RefreshRecyclerView(Context context, @Nullable AttributeSet attrs, int defStyleAttr) {
        super(context, attrs, defStyleAttr);
        setOrientation(LinearLayout.VERTICAL);

        LayoutInflater.from(context).inflate(R.layout.refresh_recycler_view_layout, this);

        initView();
    }

    public void setDistanceToRefresh(int distance) {
        this.distanceToRefresh = distance;
    }

    public void setPositionBackToLoadMore(int positionBack) {
        if (positionBack < 0) {
            throw new IllegalStateException("positionBack could not smaller than 0!!!");
        }
        this.positionBackToLoadMore = positionBack;
    }

    public void setOnRefreshListener(OnRefreshListener refreshListener) {
        this.onRefreshListener = refreshListener;
    }

    @Override
    public boolean onInterceptTouchEvent(MotionEvent e) {
        switch (e.getAction()) {
            case MotionEvent.ACTION_DOWN:
                downY = e.getRawY();
                break;
            case MotionEvent.ACTION_MOVE:
                if (isIntercept(e)) {
                    return true;
                }
                break;
        }
        return super.onInterceptTouchEvent(e);
    }

    @SuppressLint("ClickableViewAccessibility")
    @Override
    public boolean onTouchEvent(MotionEvent e) {
        switch (e.getAction()) {
            case MotionEvent.ACTION_MOVE:
                if (onMove(e)) {
                    return true;
                }
                break;
            case MotionEvent.ACTION_UP:
            case MotionEvent.ACTION_CANCEL:
                onUp();
                break;
        }
        return super.onTouchEvent(e);
    }

    private boolean isIntercept(MotionEvent event) {
        if (refreshStatus == RefreshStatus.REFRESHING) {
            return false;
        }
        float moveY = event.getRawY();
        float disY = moveY - downY;
        return (isFirstItemVisible() && disY > 0);
    }

    private boolean onMove(MotionEvent event) {
        if (!isFirstItemVisible()) {
            return false;
        }

        if (refreshStatus == RefreshStatus.REFRESHING
                || currentRunningAnimator != null) {
            return true;
        }

        if (isReadyToRefresh()) {
            if (refreshStatus != RefreshStatus.RELEASE_TO_REFRESH) {
                refreshStatus = RefreshStatus.RELEASE_TO_REFRESH;
                onPullToRefresh();
            }
        } else {
            if (refreshStatus != RefreshStatus.PULL_TO_REFRESH) {
                refreshStatus = RefreshStatus.PULL_TO_REFRESH;
                onReleaseToRefresh();
            }
        }

        float moveY = event.getRawY();
        int disY = (int) (moveY - downY);
        moveHeaderView(disY);

        return true;
    }

    private boolean isReadyToRefresh() {
        return Math.abs(getHeaderViewTopMargin() - getHeaderViewDefaultTopMargin()) >= distanceToRefresh;
    }

    private void onUp() {
        if (currentRunningAnimator != null) {
            return;
        }
        if (isReadyToRefresh()) {
            moveToRefreshPositionWithAnim();
        } else {
            resetHeaderViewWithAnim();
        }
    }

    private void onPullToRefresh() {
        headerView.onReleaseToRefresh();
    }

    private void onReleaseToRefresh() {
        headerView.onPullToRefresh();
    }

    private void onRefreshing() {
        headerView.onRefreshing();

        if (onRefreshListener != null) {
            onRefreshListener.onRefresh();
        }
    }

    public void onRefreshed() {
        headerView.onRefreshed();
        resetHeaderViewWithAnim();
        refreshStatus = RefreshStatus.NONE;
    }

    public void onLoadMoreFinished() {
        isLoadingMore = false;
        recyclerAdapter.remove(recyclerAdapter.getItemCount() - 1);
    }

    private void moveToRefreshPositionWithAnim() {
        int currentTopMargin = getHeaderViewTopMargin();
        int purposeTopMargin = 0;

        long duration = getDuration(Math.abs(purposeTopMargin - currentTopMargin));

        cancelRunningAnimator();

        currentRunningAnimator = ValueAnimator.ofInt(currentTopMargin, purposeTopMargin);
        currentRunningAnimator.addUpdateListener(animation -> {
            int value = (int) animation.getAnimatedValue();
            setHeaderViewTopMargin(value);
        });
        currentRunningAnimator.addListener(new AnimatorListenerAdapter() {
            @Override
            public void onAnimationEnd(Animator animation) {
                if (refreshStatus != RefreshStatus.REFRESHING) {
                    refreshStatus = RefreshStatus.REFRESHING;
                    onRefreshing();
                }

                currentRunningAnimator = null;
            }
        });
        currentRunningAnimator.setDuration(duration);
        currentRunningAnimator.start();
    }

    private void cancelRunningAnimator() {
        if (currentRunningAnimator != null) {
            currentRunningAnimator.cancel();
            currentRunningAnimator = null;
        }
    }

    private void resetHeaderViewWithAnim() {
        int currentTopMargin = getHeaderViewTopMargin();
        int defaultTopMargin = getHeaderViewDefaultTopMargin();
        long duration = getDuration(Math.abs(defaultTopMargin - currentTopMargin));

        cancelRunningAnimator();

        currentRunningAnimator = ValueAnimator.ofInt(currentTopMargin, defaultTopMargin);
        currentRunningAnimator.addUpdateListener(animation -> {
            int value = (int) animation.getAnimatedValue();
            setHeaderViewTopMargin(value);
        });
        currentRunningAnimator.setDuration(duration);

        currentRunningAnimator.addListener(new AnimatorListenerAdapter() {
            @Override
            public void onAnimationEnd(Animator animation) {
                currentRunningAnimator = null;
            }
        });

        currentRunningAnimator.start();
    }

    private long getDuration(int distance) {
        return (long) (distance / (float) ScreenUtils.getScreenHeightPx() * 2000);
    }

    private boolean isFirstItemVisible() {
        return findFirstCompletelyVisibleItemPosition() == 0;
    }


    private void initView() {
        headerView = findViewById(R.id.header_view);
        recyclerView = findViewById(R.id.recycler_view);
        recyclerView.setHasFixedSize(true);

        recyclerView.addOnScrollListener(new RecyclerView.OnScrollListener() {
            @Override
            public void onScrollStateChanged(RecyclerView recyclerView, int newState) {

                if (isLoadingMore) {
                    return;
                }

                if (isCouldLoadMore()) {
                    addFooterItem();
                    isLoadingMore = true;
                    if (onRefreshListener != null) {
                        onRefreshListener.onLoadMore();
                    }
                }
            }
        });
    }

    @SuppressWarnings("unchecked")
    private void addFooterItem() {
        if (recyclerAdapter != null) {
            boolean isLastVisible = isLastItemCompletelyVisible();
            BaseItemData footerData = new BaseItemData(0, BaseItemType.TYPE_LIST_FOOTER);
            recyclerAdapter.append(footerData);
            if (isLastVisible) {
                scrollToPosition(recyclerAdapter.getItemCount() - 1);
            }
        }
    }

    private boolean isCouldLoadMore() {
        int lastVisiblePosition = findLastVisibleItemPosition();
        return lastVisiblePosition >= getLastPosition() - positionBackToLoadMore;
    }

    private int getLastPosition() {
        return layoutManager.getItemCount() - 1;
    }

    private boolean isLastItemCompletelyVisible() {
        return findLastCompletelyVisibleItemPosition() == getLastPosition();
    }

    private int findFirstCompletelyVisibleItemPosition() {
        if (layoutManager instanceof LinearLayoutManager) {
            return ((LinearLayoutManager) layoutManager).findFirstCompletelyVisibleItemPosition();
        } else if (layoutManager instanceof StaggeredGridLayoutManager) {
            int[] positionArray = ((StaggeredGridLayoutManager) layoutManager).findFirstCompletelyVisibleItemPositions(null);
            return positionArray[0];
        } else {
            throw new IllegalStateException("layoutManager is unknown!!!");
        }
    }

    private int findLastVisibleItemPosition() {
        if (layoutManager instanceof LinearLayoutManager) {
            return ((LinearLayoutManager) layoutManager).findLastVisibleItemPosition();
        } else if (layoutManager instanceof StaggeredGridLayoutManager) {
            int[] positionArray = ((StaggeredGridLayoutManager) layoutManager).findLastVisibleItemPositions(null);
            return positionArray[0];
        } else {
            throw new IllegalStateException("layoutManager is unknown!!!");
        }
    }

    private int findLastCompletelyVisibleItemPosition() {
        if (layoutManager instanceof LinearLayoutManager) {
            return ((LinearLayoutManager) layoutManager).findLastCompletelyVisibleItemPosition();
        } else if (layoutManager instanceof StaggeredGridLayoutManager) {
            int[] positionArray = ((StaggeredGridLayoutManager) layoutManager).findLastCompletelyVisibleItemPositions(null);
            return positionArray[0];
        } else {
            throw new IllegalStateException("layoutManager is unknown!!!");
        }
    }

    public void setLayoutManager(RecyclerView.LayoutManager layoutManager) {
        this.layoutManager = layoutManager;
        if (recyclerView != null) {
            recyclerView.setLayoutManager(layoutManager);
        }
    }

    public void setAdapter(MyRecyclerAdapter adapter) {
        recyclerAdapter = adapter;
        if (recyclerView != null) {
            recyclerView.setAdapter(recyclerAdapter);
        }
    }

    public void addItemDecoration(RecyclerView.ItemDecoration decoration) {
        if (recyclerView != null) {
            recyclerView.addItemDecoration(decoration);
        }
    }

    public void scrollToPosition(int position) {
        if (recyclerView != null) {
            recyclerView.scrollToPosition(position);
        }
    }

    public void addHeaderView(HeaderView view) {
        if (headerView != null) {
            headerView.addView(view);

            headerView.setHeaderView(view);
            headerView.post(() -> {
                headerViewHeight = headerView.getHeight();
                distanceToRefresh = headerViewHeight;
                setHeaderViewTopMargin(-headerViewHeight);
            });
        }
    }

    private void setHeaderViewTopMargin(int topMargin) {
        LayoutParams params = (LayoutParams) headerView.getLayoutParams();
        params.topMargin = topMargin;
        headerView.setLayoutParams(params);
    }

    private void moveHeaderView(int disY) {
        int topMargin = -headerViewHeight + disY;
        setHeaderViewTopMargin(topMargin);
    }

    private int getHeaderViewTopMargin() {
        return ((LayoutParams) headerView.getLayoutParams()).topMargin;
    }

    private int getHeaderViewDefaultTopMargin() {
        return -headerViewHeight;
    }

    private enum RefreshStatus {
        NONE,
        PULL_TO_REFRESH,
        RELEASE_TO_REFRESH,
        REFRESHING
    }

    public interface OnRefreshListener {
        void onRefresh();

        void onLoadMore();
    }
}
```

####5.3 实现加载更多

**【加载更多】**的主要作用就是为了让用户看多更多的数据，一般情况下，在用户无感知的情况下加载更多的数据是最好的方案。

**实现原理：**

监听 `RecyclerView` 的 `OnScrollListener`，当满足加载更多的条件时，在 `RecyclerView` 的末尾添加一个 `item` 用于显示加载更多的UI，称之为 `footerItem`；并同时去请求数据，当加载完成后，先删除最后一个 `item`，然后再添加请求到的数据。

**加载更多的条件：**

1. 屏幕中最后一个完整显示的 `item` 的 `position` 大于指定的 `position`，一般是 `getItemCount() - 1 - N`，代表是滑动到倒数第 `N-1` 个 `item` 的时候触发加载更多。

**`MyRecyclerAdapter`：**

`footerItem` 必须占据一整行，所以 `LayoutManager` 是 `GridLayoutManager` 或者是 `StaggeredGridLayoutManager` 时，需要做特殊处理，如下：

```
public class MyRecyclerAdapter extends BaseRecyclerViewAdapter<BaseItemData, BaseItemView> {

    private ListGenerator listGenerator;

    public MyRecyclerAdapter() {
        listGenerator = new ListGenerator();
    }

    @Override
    protected BaseItemView onCreateItemView(ViewGroup parent, int viewType) {
        return listGenerator.createView(parent.getContext(), viewType);
    }

    @Override
    public void onAttachedToRecyclerView(@NonNull RecyclerView recyclerView) {
        RecyclerView.LayoutManager layoutManager = recyclerView.getLayoutManager();
        if (layoutManager instanceof GridLayoutManager) {
            ((GridLayoutManager) layoutManager).setSpanSizeLookup(new GridLayoutManager.SpanSizeLookup() {
                @Override
                public int getSpanSize(int position) {
                    return BaseItemType.TYPE_LIST_FOOTER == getItemViewType(position) ? ((GridLayoutManager) layoutManager).getSpanCount() : 1;
                }
            });
        }
    }

    @Override
    public void onViewAttachedToWindow(@NonNull ViewWrapper<BaseItemData, BaseItemView> holder) {
        if (holder.getItemViewType() == BaseItemType.TYPE_LIST_FOOTER) {
            ViewGroup.LayoutParams params = holder.getView().getLayoutParams();
            if (params instanceof StaggeredGridLayoutManager.LayoutParams) {
                ((StaggeredGridLayoutManager.LayoutParams) params).setFullSpan(true);
            }
        }
    }

    @Override
    public int getItemViewType(int position) {
        return getItem(position).getType();
    }

    @Override
    public void onViewRecycled(@NonNull ViewWrapper<BaseItemData, BaseItemView> holder) {

        if (holder.getItemViewType() == BaseItemType.TYPE_LIST_NEST) {
            ((ListNestItemView) holder.getView()).saveInstanceState();
        }
    }
}
```

`MyRecyclerAdapter` 是继承 `BaseRecyclerViewAdapter` 的。

**遇到的问题：**

1. 当在 `item` 之间利用 `ItemDecoration` 添加分割线的时候，要注意不是对最后一个 `item` 禁止偏移量，而是对 `footerItem` 禁止偏移量，要根据类型来判断。

##其他

####1. 消除系统自带的边界效果

`RecyclerView` 自带边界效果，即当滑不动的时候，会有一个滑不动的效果。

**消除方式：**

在 `xml` 中 `RecyclerView` 节点下加如下属性：

```
android:overScrollMode="never"
```

