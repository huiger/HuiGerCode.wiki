## LikeView 参数
1. 仿Twitter点赞
2. 支持默认选中，和不选中状态
3. 支持设置动画时长、View大小、默认颜色

Name | Format | 注释 |
--- | --- | ---
likeViewCirRadius | dimension | View大小
likeViewCirTime | integer | 动画时长
likeViewDefaultColor | color | 初始颜色

## TabScrollView
1. 仿新浪首页TAB
2. 使用方便，和官方TabLayout相似，一行代码实现效果

Name | Format | 注释 |
--- | --- | ---
tabTitleSize | dimension | 字体大小
tabTitleUnSelColor | color | 选中字体颜色
tabTitlePaddingLR | dimension | title左右间距
tabTitleAsLine | dimension | title与指示器间距
tabTitleLineVisible | enum | 指示器显示状态
tabTitleLineBgColor | color | 指示器颜色

## LoadingView

Name | Format | 注释 |
--- | --- | ---
loadingViewDuration | integer | 动画时长
loadingViewColor | color | 主题色

## 流光字

Name | Format | 注释 |
--- | --- | ---
animatorDuration | integer | 动画间隔
flickerColor | color | 闪动的颜色

## 个人中心的item

**基本适用任何场景**

Name | Format | 注释 |
--- | --- | ---
itemLeftImg | reference | 左边图片
itemLeftImgSize | dimension | 图片大小
itemText | string | 文字
itemTextSize | dimension | 文字大小
itemTextColor | color | 文字颜色
itemTextGravity | enum | LEFT (默认) <br/> CENTER<br/>Ridht
itemTextPaddingLeft | dimension | 文字居左距离
itemRightText | string | 右边文字
itemRightTextSize | dimension | 右边文字大小
itemRightTextColor | color | 右边文字颜色
itemRightImg | reference | 右边图片
itemRightImgSize | dimension | 右边图片大小
itemRightImgVisible | enum | GONE (隐藏) <br/> VISIBLE (显示)
itemLineVisible | enum | GONE (隐藏) <br/> VISIBLE (显示)

## 向上滚动的广告位

Name | Format | 注释 |
--- | --- | ---
limitCount | integer | 显示数量
limitDurationTime | integer | 滚动速度
limitPeriodTime | integer | 停留时间

**使用方法**

```java
LimitScrollView limitScrollView = (LimitScrollView) findViewById(R.id.limitView);
        limitScrollView.setAdapter(new LimitScrollView.LimitScrollViewAdapter() {
            @Override
            public int getCount() {
                return 3;
            }

            @Override
            public View getView(int position) {
                // 滚动的广告位布局
                View view = LayoutInflater.from(TestLimitActivity.this).inflate(R.layout.limit_scrollview, null);
                return view;
            }
        });
        // 开启滚动
        limitScrollView.startScroll();

```



















































