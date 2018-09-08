### CView的使用：
<h4>ButtonPopupWindow底部弹窗的使用:</h4>

``` java 
if(buttonPopupWindow==null){
    String [] strings = new String[]{"复制","粘贴","取消"};
    buttonPopupWindow = new ButtonPopupWindow(mContext,strings  , new ButtonPopupWindow.OnSelectItemListener() {
          @Override
          public void onSelectItemOnclick(int position,String tabName) {
              showToast("点击了"+tabName);
              buttonPopupWindow.dismiss();
          }
    });
}
if(buttonPopupWindow.isShowing()){
    buttonPopupWindow.dismiss();
    return;
}
//details_comment_rootView：父布局ID
buttonPopupWindow.showPopupWindow(details_comment_rootView, Gravity.BOTTOM,0,0);
```

<h4>RecyclerViewDivider万能分割线的使用:</h4>

``` java
//上下文,分割线的方向,分割线的宽度,分割线的颜色
recycler.addItemDecoration(new RecyclerViewDivider(mContext,LinearLayoutManager.HORIZONTAL,1,R.color.gary));
```

<h4>CuttingImageView自定义圆角的使用:</h4>

``` java
<m.b.cview.CuttingImageView
	xmlns:app="http://schemas.android.com/apk/res-auto"
	android:id="@id/user_head"
	android:layout_width="100dp"
	android:layout_height="100dp"
	android:src="@mipmap/default_head_image"
	app:border_width="0dp"
	app:border_color="@color/transparent" />
```
<h4>PagerSlidingTabStrip的使用:</h4>

``` java 
 * 滑动指示器属性说明：
 * pst：sindicatorcolor颜色 在视图的底部的全宽度的线
 * pst：sunderlinecolor颜色选项卡之间的分隔
 * pst：sdividercolor颜色 滑动指示器
 * pst：sindicatorheightheight在视图的底部的全宽度的线
 * pst：sunderlineheight高度
 * pst：sdividerpadding顶部和底部填充的分频器
 * pst：stabpaddingleftright左、右填充每个选项卡
 * pst：sscrolloffset卷轴被选择的标签的偏移
 * pst：stabbackground背景绘制的每个标签，应该是一个statelistdrawable
 * pst：sshouldexpand如果设置为TRUE，每个标签都给予同样的重量，默认为false
 * pst：stextallcaps如果为真，所有选项卡标题都是大写，默认为true

<m.b.cview.PagerSlidingTabStrip
	xmlns:app="http://schemas.android.com/apk/res-auto"
	android:id="@id/new_search_tabs"
	android:layout_width="match_parent"
	android:layout_height="match_parent"
	android:background="@color/white"
	android:textColor="@color/maintab_topbar_bg_color"
	android:textSize="16.0dip"
	app:pstsDividerColor="@color/transparent"
	app:pstsIndicatorColor="@color/maintab_topbar_bg_color"
	app:pstsIndicatorHeight="3.0dip"
	app:pstsDividerPadding="2dp"
	app:pstsShouldExpand="true"
	app:pstsUnderlineHeight ="50dp"
	app:pstsTabPaddingLeftRight="15.0dip"
	app:selectedTabTextColor="@color/maintab_topbar_bg_color"
	app:pstsUnderlineColor="@color/transparent"
/>
```




