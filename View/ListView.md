##ListView

`ListView` 是用于展示列表的。

###一、ListView 的使用

####1.1 第一步：在 xml 中定义 ListView

```
<ListView
    android:id="@+id/list_view"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:clipToPadding="false"
    android:divider="#00000000"
    android:dividerHeight="8dp"
    android:fadingEdge="none"
    android:fastScrollEnabled="false"
    android:listSelector="#00000000"
    android:overScrollMode="never"
    android:persistentDrawingCache="scrolling"
    android:scrollingCache="true"
    android:smoothScrollbar="true" />
```

**分割线：**

```
  android:divider="#00000000"
  android:dividerHeight="8dp"
```

####1.2 第二步：定义 Adapter

新建一个 `Adapter` 继承 `BaseAdapter`，如下：

```
public class MyListAdapter extends BaseAdapter {

    private List<BaseItemData> dataList;
    private LayoutInflater layoutInflater;
    private ListBannerView listBannerView;

    public MyListAdapter(Context context, List<BaseItemData> dataList, ListBannerView listBannerView) {
        this.dataList = dataList;
        layoutInflater = LayoutInflater.from(context);
        this.listBannerView = listBannerView;
    }

    @Override
    public int getCount() {
        return dataList.size();
    }

    @Override
    public Object getItem(int position) {
        return dataList.get(position);
    }

    @Override
    public long getItemId(int position) {
        return position;
    }

    @Override
    public View getView(int position, View convertView, ViewGroup parent) {
        if (dataList.get(position).getType() == BaseItemType.TYPE_LIST_BANNER) {
            return listBannerView;
        } else {
            ViewHolder viewHolder;
            if (convertView == null || convertView.getTag() == null) {
                convertView = layoutInflater.inflate(R.layout.list_normal_item_view, null);
                viewHolder = new ViewHolder();
                viewHolder.textView = convertView.findViewById(R.id.text);
                convertView.setTag(viewHolder);
            } else {
                viewHolder = (ViewHolder) convertView.getTag();
            }
            viewHolder.textView.setText(String.valueOf(dataList.get(position).getData()));
            return convertView;
        }
    }

    private static class ViewHolder {
        private TextView textView;

    }
}
```

主要逻辑是在 `getView()` 方法中，初始化 `itemView`，且设置数据等。

####1.3 第三步：ListView 与 Adapter 进行关联

```
listView = view.findViewById(R.id.list_view);
listBannerView = new ListBannerView(getContext());
adapter = new MyListAdapter(getContext(), getTestData(), listBannerView);
listView.setAdapter(adapter);
```

```
private List<BaseItemData> getTestData() {
    List<BaseItemData> dataList = new ArrayList<>();
    dataList.add(new BaseItemData(1, BaseItemType.TYPE_LIST_BANNER));
    for (int i = 0; i < 50; i++) {
        dataList.add(new BaseItemData("data - " + i, BaseItemType.TYPE_LIST_NORMAL));
    }
    return dataList;
}
```

###二、ListView 原理

![](images/ListView.png)

如上图所示，`ListView` 只会加载一屏的 `item`，其他看不见的 `item` 并不会加载，且还有回收机制 `RecycleBin`。

当 `item` 移出屏幕后，会被 `RecycleBin` 保存下来，当下一个 `item` 滑入屏幕的时候，就是从 `RecycleBin` 中取出备用的 `item`。

**`BaseAdapter#getView(int position, View convertView, ViewGroup parent)` 方法三个参数：**

1. `position`: 位置，即第几个 `item`；
2. `convertView`: 这就是从回收机制中取出的 `View`；这些 `View` 都是从屏幕移出后，被 `RecycleBin` 回收的 `View`；
3. `parent`: 就是该 `ListView`。

每个 `item` 都会调用一次 `getView()` 方法，但是只有当该 `item` 出现在屏幕中的时候才会调用。

**每次 `getView()` 方法的执行时间应该控制在多少毫秒之内？**

>1秒之内屏幕可以完成30帧的绘制，人才能看到它比较流畅，（苹果是接近60帧，高于60之后人眼也无法分辨）。
>为了获得更流畅的效果，android 系统以每秒 60 帧的频率工作；
>
>每帧可使用的时间：1000ms/60 = 16.67 ms
>
>一般屏幕可以显示6个 Item：16.67ms/6 = 2.78ms
>
>再加上 Handler 处理消息的时间，因此，最好是2毫秒之内就完成一次 `getView()` 方法
>
>当然也可以按每秒30帧的频率来算，每秒30帧，用户也是感觉到比较流畅的。

###三、ListView 的优化

####3.1 复用 convertView

`convertView` 就是从 `RecycleBin` 中取出的 `itemView`，可以复用；否则就是去 `inflate` 一个 `View`。

`LayoutInflater#inflate()` 相对来说也是一个比较耗时的任务，所以我们尽可能复用 `convertView`，减少 `inflate()`。

**带来的问题：**

复用 `convertView`，必须重置 `convertView` 的状态以及数据，否则就会出现数据混乱的场景。尤其是异步操作，如图片加载；**当 `convertView` 被复用后，必须停止有关该 `convertView` 的异步操作，且取消监听 `listener`。**

####3.2 使用 ViewHolder 的模式

`ViewHolder` 可以通过 `View#setTag()` 方法保存下来，下次复用 `convertView` 的时候，就不需要再次 `findViewById()` 了。

`findViewById()` 操作是一个树查的过程，是一个耗时的操作，所以尽可能少调用 `findViewById()`。

####3.3 getView() 方法中禁止做耗时任务

耗时任务可以采用异步的方式。

尽可能减少逻辑判断，尤其是耗时的逻辑。

####3.4 快速滑动时，不要去加载图片

？？？

####3.5 关闭 scrollingCache 和 animateCache

将 `ListView` 的 `scrollingCache` 和 `animateCache` 设置为 `false`，默认是 `true`。

在某些机型上特别管用，如：华为 `P7`。

####3.6 尽可能减少 item 的 layout 层级

`item` 中的布局尽可能简单，层级尽可能少。

###四、ListView 的下拉刷新和上拉加载

`ListView` 提供了 `addHeaderView()` 和 `addFooterView()` 的方法用于添加下拉刷新和上拉加载的 `View`。

**原理解释：** 从 `setAdapter()` 方法开始

```
 @Override
 public void setAdapter(ListAdapter adapter) {
     if (mAdapter != null && mDataSetObserver != null) {
         mAdapter.unregisterDataSetObserver(mDataSetObserver);
     }
     resetList();
     mRecycler.clear();
     if (mHeaderViewInfos.size() > 0|| mFooterViewInfos.size() > 0) {
         mAdapter = wrapHeaderListAdapterInternal(mHeaderViewInfos, mFooterViewInfos, adapter);
     } else {
         mAdapter = adapter;
     }
     ......
}
```
如果调用了上述两个方法，`mHeaderViewInfos` 和 `mFooterViewInfos` 就不为空，就会走 `wrapHeaderListAdapterInternal()` 方法。

```
protected HeaderViewListAdapter wrapHeaderListAdapterInternal(
        ArrayList<ListView.FixedViewInfo> headerViewInfos,
        ArrayList<ListView.FixedViewInfo> footerViewInfos,
        ListAdapter adapter) {
    return new HeaderViewListAdapter(headerViewInfos, footerViewInfos, adapter);
}
```
此方法就会创建一个 `HeaderViewListAdapter` 作为该 `ListView` 的 `adapter`。

可以查看 `HeaderViewListAdapter#getView()` 方法，如下：

```
public View getView(int position, View convertView, ViewGroup parent) {
    // Header (negative positions will throw an IndexOutOfBoundsException)
    int numHeaders = getHeadersCount();
    if (position < numHeaders) {
        return mHeaderViewInfos.get(position).view;
    }
    // Adapter
    final int adjPosition = position - numHeaders;
    int adapterCount = 0;
    if (mAdapter != null) {
        adapterCount = mAdapter.getCount();
        if (adjPosition < adapterCount) {
            return mAdapter.getView(adjPosition, convertView, parent);
        }
    }
    // Footer (off-limits positions will throw an IndexOutOfBoundsException)
    return mFooterViewInfos.get(adjPosition - adapterCount).view;
}
```

由上述可知，`ListView#addHeaderView()` 和 `addFooterView()` 方法其实就是通过 `HeaderViewListAdapter` 添加给 `ListView` 的；跟其他 `item` 一样，也是以 `item` 的形式存在。

最后可以通过 `headerView` 和 `footerView` 的 `paddingTop` 来控制显示和隐藏。

###备注

1. `ListView` 设置 `OnScrollListener` 之后，`onScrollStateChanged` 方法监听不到利用惯性滑动的事件。只能监听到由于惯性的原因，开始滑动了，但是此惯性滑动过程中是监听不到的，`onScroll()` 方法是可以监听到所有的事件，包括由于惯性滑动的事件。





