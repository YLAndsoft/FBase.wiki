基于AlertView开源封装，只选择性的封装了3种，有需要使用其他,请自行前往[AlertView](https://github.com/Bigkoo/Android-AlertView)查看demo

<h4>使用:<h4/>
拍照选择视图：

``` java
AV.showPhoto(mContext, new AV.OnSelectClickListener() {
   @Override
   public void onSelectListener(int position) {
       showToast("点击了第" + position + "个");
   }
});
```
<br>
提示视图：

``` java
AV.showSucess(mContext, "检查结果","没有任何毛病！");
```
<br>
选择视图：

``` java 
  AV.showSelectView(mContext, 
                    "举报",//标题
                    new String[]{"色情"}, //红色选择字体
                    new String[]{"低俗","诈骗","赌博","与内容无关"},//蓝色选择字体
                    new AV.OnSelectClickListener() { //点击事件回调
     @Override
     public void onSelectListener(int position) {
         showToast("点击了第" + position + "个");
     }
  });
```




