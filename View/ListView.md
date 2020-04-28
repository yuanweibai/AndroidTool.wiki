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



