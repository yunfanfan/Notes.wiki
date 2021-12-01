kuaiyijia开发

# 12.1

开始二级页面UI的制作，首先梳理一遍有哪些功能点。

## 顶栏：更换当前网点

选择弹出框中的网点后，右上方的地址会改变，左上方是单位名。

一个单位有多个网点。也就是说这里是更换“当前单位的网点”。

## 搜索栏

搜索运单号，在数据库中查询运单号

## 扫码

扫的什么码？

## 功能1：新运单

点击新运单后，会选择网点，然后进入“新增运单”页面填写表单：

第一行的目标网点可以点击进行更换。

## 功能2：发运

进入发运管理

## 功能3：收货

进入收货管理

## 功能4：新退单

填写退单表单

## 功能5：取货

进入取货管理

# 11.30

开始实现无限轮播，以及添加图片

## 添加图片

adapter读取图片资源，把之前的`android.R.color.holo_orange_light`改成图片地址`R.drawable.banner_index_1`就好了。

```java
public VpAdapter(Context context) {
        mContext = context;
        if (backgrounds == null) {
            backgrounds = new ArrayList<>();
            backgrounds.add(R.drawable.banner_index_1);
            backgrounds.add(R.drawable.banner_index_2);
            backgrounds.add(R.drawable.banner_index_3);
            backgrounds.add(android.R.color.holo_orange_light);
            backgrounds.add(android.R.color.holo_purple);
        }
    }
```

## 无限轮播

 [学习笔记：使用ViewPager2实现简易轮播图 - 极客分享](https://www.geek-share.com/detail/2806024043.html)

按照[ViewPager2打造Banner轮播图 - 掘金](https://juejin.cn/post/7033682748011511822)来实现

### registerOnPageChangeCallback如何使用

终于找到一个讲[学不动也要学！ ViewPager2新特性 - SegmentFault 思否](https://segmentfault.com/a/1190000040776552)

附上一段kotlin和java代码对比

```java
viewPager2.registerOnPageChangeCallback(new ViewPager2.OnPageChangeCallback() {
            @Override
            public void onPageScrolled(int position, float positionOffset, int positionOffsetPixels) {
                super.onPageScrolled(position, positionOffset, positionOffsetPixels);
            }

            @Override
            public void onPageSelected(int position) {
                currentPosition = position;
            }

            @Override
            public void onPageScrollStateChanged(int state) {
                super.onPageScrollStateChanged(state);
            }
        });
```

```kotlin
bannerVp.registerOnPageChangeCallback(object :
    ViewPager2.OnPageChangeCallback() {
    override fun onPageSelected(position: Int) {
        currentPosition = position
    }
    override fun onPageScrollStateChanged(state: Int) {
        //只有在空闲状态，才让自动滚动
        if (state == ViewPager2.SCROLL_STATE_IDLE) {
            if (currentPosition == 0) {
                bannerVp.setCurrentItem(adapter.itemCount - 2, false)
            } else if (currentPosition == adapter.itemCount - 1) {
                bannerVp.setCurrentItem(1, false)
            }
        }
    }
})

```

分析下面这段代码：

```java
if (state == ViewPager2.SCROLL_STATE_IDLE) {
                    Log.d("getItemCount()=", Integer.toString(adapter.getItemCount()));
                    viewPager2.setCurrentItem(adapter.getItemCount() -2, false);
                } else if (currentPosition == adapter.getItemCount() - 1) {
                    Log.d("getItemCount2()=", Integer.toString(adapter.getItemCount()));
                    viewPager2.setCurrentItem(1, false);
                }
```

```bash
D/currentpage: 0 //刚进app第一个界面，position为0
D/currentpage: 1 //手动向右滑动，position到了1
D/getItemCount()=: 5 //进入了第一个if，执行了setCurrentItem(5-2)
D/currentpage: 3 //页面一共有5个，从0开始，分别是0，1，2，3，4
D/currentpage: 3 //页面3，0和3页面是一样的，1和4是一样的
```

之前代码基本是没问题的，就是第一个if条件写错了

按照这个表格来的话是完全没有问题的：

| 位置                                       | 处理                                           |
| ------------------------------------------ | ---------------------------------------------- |
| currentPosition == `0`                     | setCurrentItem(`adapter.itemCount - 2`, false) |
| currentPosition == `adapter.itemCount - 1` | setCurrentItem(`1`, false)                     |

```java
if (currentPosition == 0) {
	viewPager2.setCurrentItem(adapter.getItemCount() -2, false);
	} else if (currentPosition == adapter.getItemCount() - 1) {
		viewPager2.setCurrentItem(1, false);
}
```

## 自动滑动

```java
//自动连播
        Thread mLoop = new Thread(new Runnable() {
            @Override
            public void run() {
                int currentItem = viewPager2.getCurrentItem();
                viewPager2.setCurrentItem(currentItem + 1);
                viewPager2.postDelayed(this, 2500);
            }
        });
        viewPager2.postDelayed(mLoop, 2500);
```

照这样写会有个小bug，没有找到原因，运行状态如下：

```bash
D/currentpage: 0
D/banner：: onPageScrollStateChanged: 到第0页了，设置page为3
D/currentpage: 3
D/currentpage: 1
D/currentpage: 3
D/currentpage: 3
D/currentpage: 3
D/currentpage: 3
D/currentpage: 3
D/currentpage: 3
D/currentpage: 3
D/currentpage: 3
D/currentpage: 4
```

到第四页了，没有促发连播，需要手动往右划一下，才能继续运行。

既然不会自动促发，那我就来手动促发，添加一段if判断

```java
if (currentItem == 4) {
   Log.d(TAG, "thread: 到第4页了，设置page为1");
   viewPager2.setCurrentItem(1, false);
}
```

运行完美！