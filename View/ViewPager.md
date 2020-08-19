##ViewPager 

[ViewPager 超详解：玩出十八般花样](https://juejin.im/post/5a4c2f496fb9a044fd122631)

[ViewPager 切换效果](https://github.com/OCNYang/PageTransformerHelp)

`ViewPager` 是 `android.support.v4` 中提供的控件，它没有自定义的属性。

1. `ViewPager` 的简单使用；
2. `ViewPager` 的 `Adapter` 介绍；
3. `ViewPager` 切换效果。
4. `ViewPager` + `TabLayout`；
5. `ViewPager` 轮播+指示器；


###一、简单使用

####1.1 布局文件中定义 ViewPager

```
<android.support.v4.view.ViewPager
    android:id="@+id/view_pager"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:overScrollMode="never" />
```

`android:overScrollMode="never"` 可以消除滑动到最后一个或者第一个的时候的边缘效果。

####1.2 定义 Adapter

```
public class ViewPagerAdapter extends PagerAdapter {

    private List<View> itemViewList;

    public ViewPagerAdapter(List<View> itemViewList) {
        this.itemViewList = itemViewList;
    }

    @Override
    public int getCount() {
        return itemViewList.size();
    }

    @Override
    public boolean isViewFromObject(View view, Object object) {
        return view == object;
    }

    @Override
    public Object instantiateItem(ViewGroup container, int position) {
        View view = itemViewList.get(position);
        container.addView(view);
        return view;
    }

    @Override
    public void destroyItem(ViewGroup container, int position, Object object) {
        container.removeView(itemViewList.get(position));
    }

    public void update(List<View> viewList) {
        itemViewList.clear();
        itemViewList.addAll(viewList);
        notifyDataSetChanged();
    }
}
```

####1.3 关联 ViewPager 与 Adapter

```
public class ViewPagerActivity extends BaseActivity {

    private ViewPager viewPager;
    private ViewPagerAdapter adapter;

    @Override
    protected void onCreate(@Nullable Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_view_pager);

        viewPager = findViewById(R.id.view_pager);
        adapter = new ViewPagerAdapter(getTestView());
        viewPager.setAdapter(adapter);
    }

    private List<View> getTestView() {
        List<View> result = new ArrayList<>();
        int[] colorArray = new int[]{Color.RED, Color.BLUE, Color.YELLOW, Color.GREEN};
        Random random = new Random();
        for (int i = 0; i < 10; i++) {
            View view = LayoutInflater.from(this).inflate(R.layout.view_test_1, null);
            view.setBackgroundColor(colorArray[random.nextInt(colorArray.length)]);
            TextView msgText = view.findViewById(R.id.msg_text);
            msgText.setText(String.valueOf(i));

            result.add(view);
        }

        return result;
    }
}
```

上述是将 `View` 作为 `ViewPager` 的元素，同时还可以把 `Fragment` 作为 `ViewPager` 的元素。

###二、Adapter 的使用

`support.v4` 库提供了三个 `Adapter`，且都为抽象类:

1. `PagerAdapter`: 基类，其他 `Adapter` 都是继承此 `Adapter`；
2. `FragmentPagerAdapter`: 
3. `FragmentStatePagerAdapter`: 

####2.1 PagerAdapter

`PagerAdapter` 是所有 `Adapter` 的基类，是一个抽象类，提供了两个抽象方法：

1. `getCount()`：返回 `ViewPager` 中元素的数量；
2. `isViewFromObject(@NonNull View view, @NonNull Object object)`: 判断 `View` 是否从 `Object` 中来的；

**重要方法：**

```
public Object instantiateItem(@NonNull ViewGroup container, int position) {

}
```

此方法是创建 `ViewPager` 中的元素，`container` 就是此 `ViewPager`，`position` 代表的是创建的位置。

```
public void destroyItem(@NonNull ViewGroup container, int position, @NonNull Object object) {

 }
```

此方法是销毁 `ViewPager` 中的元素，`container` 就是此 `ViewPager`，`position` 代表的是销毁的位置，`object` 就是要销毁的对象。

**默认情况下，`ViewPager` 会保证 "当前、前一个、后一个" 这三个元素是已经创建好的。**

因此，刚进入 `ViewPager` 页面的时候，`instantiateItem()` 方法会执行两次，创建 0 和 1 位置的 `Object`，之后，每向后滑动一个，就执行一次，假如滑动后的位置是3，那创建的就是位置4的 `Object`，从而保证 **后一个** 元素是准备好的；同时也会调用 `destroyItem()` 方法，销毁多余的对象，即除了 **当前、前一个、后一个** 以外的元素。

**举例：**

从位置3滑动到位置4，那位置5的对象就会被创建，即位置5调用 `instantiateItem()` 方法，位置2的对象就会被销毁，即位置2调用 `destroyItem()` 方法。


####ViewPager#setOffscreenPageLimit(int limit)

此方法是指左右各预加载几个元素，默认值是1，这也是**“默认情况下，`ViewPager` 会加载好 "当前、前一个、后一个" 这三个元素”**的原因。

**举例：**

如果 `ViewPager#setOffscreenPageLimit(4)`，则 `ViewPager` 就会左右各预加载4个，包含当前的元素，总共 9 个元素；即**`ViewPager` 会保证加载好左右各4个，还有当前的，总共9个元素。**

**不能设置为0，原因如下：** `DEFAULT_OFFSCREEN_PAGES == 1`

```
public void setOffscreenPageLimit(int limit) {
    if (limit < DEFAULT_OFFSCREEN_PAGES) {
        Log.w(TAG, "Requested offscreen page limit " + limit + " too small; defaulting to "
                + DEFAULT_OFFSCREEN_PAGES);
        limit = DEFAULT_OFFSCREEN_PAGES;
    }
    if (limit != mOffscreenPageLimit) {
        mOffscreenPageLimit = limit;
        populate();
    }
}
```

因此只要是小于1的，都会强制设置成1。

如果 `ViewPager` 的元素是 `View` 对象，则可以继承此 `PagerAdapter`，如上述例子 `ViewPagerAdapter`。

####2.2 FragmentPagerAdapter

`FragmentPagerAdapter` 是继承 `PagerAdapter` 的，他内部实现 `instantiateItem()` 、`destroyItem()`、`isViewFromObject()` 等方法。

我们只需要实现如下两个方法即可：

1. `getCount()`：这是 `PagerAdapter` 提供的；
2. `getItem(int position)`：这是 `FragmentPagerAdapter` 提供的，返回一个 `Fragment` 对象。

具体实现如下：

```
public class FragmentAdapter extends FragmentPagerAdapter {

    private List<Fragment> fragmentList;

    public FragmentAdapter(FragmentManager manager, List<Fragment> fragments) {
        super(manager);

        this.fragmentList = fragments;
    }

    @Override
    public int getCount() {
        return fragmentList.size();
    }

    @Override
    public Fragment getItem(int position) {
        return fragmentList.get(position);
    }
}
```

可以详细看一下 `FragmentPagerAdapter` 的创建与销毁，如下：

**先看销毁过程，如下：**

```
@Override
public void destroyItem(ViewGroup container, int position, Object object) {
    if (mCurTransaction == null) {
        mCurTransaction = mFragmentManager.beginTransaction();
    }
  
    mCurTransaction.detach((Fragment)object);
}
```

可以看到，销毁的时候，只是调用 `mCurTransaction.detach((Fragment)object)`，`detach` 只是把 `Fragment` 从 `Activity` 中分离出来，并把 `Fragment` 的 `View` 销毁，但是 `Fragment` 的实例并不会销毁，且仍然存在 `FragmentManager` 中。

**再看创建过程，如下：**

```
public Object instantiateItem(ViewGroup container, int position) {
    if (mCurTransaction == null) {
        mCurTransaction = mFragmentManager.beginTransaction();
    }
    final long itemId = getItemId(position);
    // Do we already have this fragment?
    String name = makeFragmentName(container.getId(), itemId);
    
    //从 FrgmentManager 中获取
    Fragment fragment = mFragmentManager.findFragmentByTag(name);
    if (fragment != null) {
        if (DEBUG) Log.v(TAG, "Attaching item #" + itemId + ": f=" + fragment);
        mCurTransaction.attach(fragment);
    } else {
    
        // 新添加一个 Fragment
        fragment = getItem(position);
        if (DEBUG) Log.v(TAG, "Adding item #" + itemId + ": f=" + fragment);
        mCurTransaction.add(container.getId(), fragment,
                makeFragmentName(container.getId(), itemId));
    }
    if (fragment != mCurrentPrimaryItem) {
        fragment.setMenuVisibility(false);
        fragment.setUserVisibleHint(false);
    }
    return fragment;
}
```

可以看到，首先是从 `FragmentManager` 中获取 `Fragment`，如果不为空，就 `attach`，否则就重新添加。

我们知道在销毁的时候，只是 `detach` 了，所以在创建的时候，只要是创建过的，都是可以通过 `name`  从 `FragmentManager` 找到的。**因此 `FragmentPagerAdapter` 会在 `FragmentManager` 中保存所有加载过的 `Fragment` 的实例，如果 `ViewPager` 中元素多的话，就会造成占用内存过大。**

**总结：**

`FragmentPagerAdapter` 在销毁 `Fragment` 的时候，并不会移除此 `Fragment`，只是 `detach` 了，`FragmentManager` 中依然保留着此 `Fragment` 对象，占用着内存；因此 `FragmentPagerAdapter` 不适合有很多元素的情况，一般3、4个元素足以。

####2.3 FragmentStatePagerAdapter

`FragmentStatePagerAdapter` 也是继承 `PagerAdapter` 的，他内部实现了 `instantiateItem()` 、`destroyItem()`、`isViewFromObject()` 等方法。

我们只需要实现如下两个方法即可：

1. `getCount()`：这是 `PagerAdapter` 提供的；
2. `getItem(int position)`：这是 `FragmentStatePagerAdapter` 提供的，返回一个 `Fragment` 对象。

具体实现与 `FragmentPagerAdapter` 是一样的。

主要看一下 `FragmentStatePagerAdapter` 的创建与销毁过程，如下：

**先看销毁过程，如下：**

```
@Override
public void destroyItem(ViewGroup container, int position, Object object) {
    Fragment fragment = (Fragment) object;
    if (mCurTransaction == null) {
        mCurTransaction = mFragmentManager.beginTransaction();
    }
   
    while (mSavedState.size() <= position) {
        mSavedState.add(null);
    }
    mSavedState.set(position, fragment.isAdded()
            ? mFragmentManager.saveFragmentInstanceState(fragment) : null);
    mFragments.set(position, null);
    mCurTransaction.remove(fragment);
}
```

可以看到，主要有如下几步：

1. 如果此 `Fragment` 已经添加了，就把此 `Fragment` 的一些状态封装成一个 `Save
dState` 对象保存在 `mSavedState` 对象中。
2. 把此 `Fragment` 对象从 `mFragments` 对象中移除；
3. 把此 `Fragment` 对象从 `FragmentManager` 中移除，这是彻底移除，`Fragment` 对象也会在垃圾回收时被销毁。

**再看创建过程，如下：**

```
public Object instantiateItem(ViewGroup container, int position) {

    if (mFragments.size() > position) {
        Fragment f = mFragments.get(position);
        if (f != null) {
            return f;
        }
    }
    if (mCurTransaction == null) {
        mCurTransaction = mFragmentManager.beginTransaction();
    }
    Fragment fragment = getItem(position);

    if (mSavedState.size() > position) {
        Fragment.SavedState fss = mSavedState.get(position);
        if (fss != null) {
            fragment.setInitialSavedState(fss);
        }
    }
    while (mFragments.size() <= position) {
        mFragments.add(null);
    }
    fragment.setMenuVisibility(false);
    fragment.setUserVisibleHint(false);
    mFragments.set(position, fragment);
    mCurTransaction.add(container.getId(), fragment);
    return fragment;
}
```

可以看到，主要有如下几步：

1. 先从 `mFragments` 中取，**如果有该位置的 `Fragment` 对象就返回**，`mFragments` 中存放的都是已经添加好的 `Fragment`；
2. 如果 `mFragments` 中没有，就通过 `getItem()` 方法获取一个新的 `Fragment`；并从 `mSavedState` 中取出该位置对应的 `SavedState` 对象，然后通过 `fragment.setInitialSavedState(fss)` 初始化该 `Fragment` 的状态，再然后，就添加到 `FragmentManager` 中，同时也保存在 `mFragments` 对象中。

**总结：**

`FragmentStatePagerAdapter` 在销毁 `Fragment` 的时候会彻底从 `FragmentManager` 中移除，移除后的 `Fragment` 对象随时可能被回收，但是在移除之前，会把此 `Fragment` 对象的状态保存下来；在创建的时候，会先从 `mFragments` 对象中获取，找到立即返回；如果没有找到，就通过 `getItem()` 得到一个 `Fragment` 对象，并取出该位置保存的状态，新的 `Fragment` 就会初始化此状态，并添加到 `FragmentManager` 中。**因此 `FragmentStatePagerAdapter` 适合多元素的情况。**

####2.4 总结

1. `PagerAdapter` 是基类，适合以 `View` 为元素的情况，且方便自定义创建和销毁的方法；
2. `FragmentPagerAdapter` 适合少量（3、4个）的元素情况，它在销毁 `Fragment` 的时候，只是 `detach` 了，并不会 `remove`，内存中仍然有此 `Fragment` 对象；
3. `FragmentStatePagerAdapter` 适合多元素（10以上）的情况，它在销毁 `Fragment` 的时候，是直接 	`remove` 的，并不会在内存中保存此 `Fragment` 对象。

###三、ViewPager 的切换效果

[ViewPager 切换效果](https://github.com/OCNYang/PageTransformerHelp)

[16 种 viewpager 切换动画，早晚用得上](https://github.com/AndroidMsky/ViewPagerAnimation)

`ViewPager` 的切换效果主要是通过 `ViewPager.PageTransformer` 实现的，如下：

```
viewPager.setPageTransformer(false, new ViewPager.PageTransformer() {
    @Override
    public void transformPage(@NonNull View page, float position) {
    }
});
```

- `page`: 就是对应的每个元素的 `View`，如果以 `View` 为元素就是该 `View`，如果以 `Fragment` 为元素，就是该 `Fragment#onCreateView()` 返回的 `View`；
- `position`: 代表每个 `page` 的移动状态，是动态变化的。

**`position` 的变化过程：**

![](images/view_pager_transform.jpg)

`position` 的变化范围就是 **(起点，终点]**，不包含起点，但是包含终点。

如手指向左滑一个，当前 `Page` 的变化范围就是 **(0,-1-offset]**。

上图中的 `n` 是由 `ViewPager#setOffscreenPageLimit(int litmit)` 来控制的，`limit` 默认是 `1`。

上图中的 `offset` 是由 `viewPager.getPageMargin() / (float) page.getWidth()` 来决定的，我们可以通过 `ViewPager#setPageMargin(int marginPixels)` 来设置 `pageMargin`，默认 `pageMargin` 是 `0`，因此 `offset` 默认是 `0`。






