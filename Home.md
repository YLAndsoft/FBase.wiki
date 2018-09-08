
此依赖是平常开发中对Activity的一个封装,以及经常使用的一些工具及自定义View等等。
=======
使用：
========
### BaseApplication:<br>
![image](https://github.com/YLAndsoft/FBase/blob/master/baseApplication.jpg)<br>
### BaseActivity:<br>
![image](https://github.com/YLAndsoft/FBase/blob/master/baseActivity.jpg)<br>
### BaseNetActivity: 
<h4 id="1.1">在BaseActivity基础上增加了以下三个方法</h4><br>

![image](https://github.com/YLAndsoft/FBase/blob/master/baseNetActivity.jpg)<br>
### BaseFragment:<br>
![image](https://github.com/YLAndsoft/FBase/blob/master/baseFragment.jpg)<br>
### BaseFragmentActivity:<br>
![image](https://github.com/YLAndsoft/FBase/blob/master/baseFragmentActivity.jpg)<br>
### BaseLazyLoadFragment:<br>
![image](https://github.com/YLAndsoft/FBase/blob/master/baseLazyLoadFragment.jpg)<br>
### BaseNetFragment:
<h4 id="1.1">在BaseFragment基础上增加了以下三个方法</h4><br>

![image](https://github.com/YLAndsoft/FBase/blob/master/baseNetFragment.jpg)<br>

<h4 id="1.1">Base类相同的几个方法：</h4>
1.吐司：showToast(String msg)<br>
2.打印日志：showLog(int level,String msg)<br>
3.隐藏软件盘:hideSoftInput()<br>
4.显示软键盘:showInputMethod()<br>
5.返回：直接在点击需要返回的控件中加：<br>android:onClick="toBack"<br>(fragment类里面是没有toBlack方法的)

``` java
    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="返回"
        android:onClick="toBack"
        android:textSize="18dp"/>
```


<h4 id="1.1">Base类使用需要注意的地方：</h4>
1.BaseActivity：状态栏相关:<br>提供相应的get,set方法<br>

``` java 
    // 是否沉浸状态栏,默认true
    private boolean isSetStatusBar = true;
    // 是否允许全屏,默认true
    private boolean mAllowFullScreen = true;
    // 是否设置状态栏颜色,默认true,默认颜色为：colorPrimary:#3F51B5
    private boolean isSetActionBarColor = true;
    // 是否禁止旋转屏幕 false:禁止，true:不禁止,,默认false
    private boolean isAllowScreenRoate = false;<br>
```
<h4>请在绑定布局之前设置：<h4/>

``` java 
    @Override
    public int bindLayout() {//绑定布局
        //设置状态栏颜色
        setSetActionBarColor(true,R.color.colorPrimary);
        //是否允许屏幕旋转
        setScreenRoate(false);
        //是否设置沉浸状态栏
        setSteepStatusBar(true);
        //是否允许全屏
        setAllowFullScreen(true);
        return R.layout.activity_main;
    }
```

2.在使用BaseActivty的时候：界面头部出现显示不全，部分在屏幕上方。请在布局的最外层布局中添加：<br>
android:fitsSystemWindows="true"<br>

``` java
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:fitsSystemWindows="true">
   ...
</LinearLayout>
```


