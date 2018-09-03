####FP提示框
<h4>FP提示框</h4>

``` java 
    /*** 枚举类型*/
    public enum FProgressHUDMaskType {
        None,  // 允许遮罩下面控件点击
        Clear,     // 不允许遮罩下面控件点击
        Black,     // 不允许遮罩下面控件点击，背景黑色半透明
        Gradient,   // 不允许遮罩下面控件点击，背景渐变半透明
        ClearCancel,     // 不允许遮罩下面控件点击，点击遮罩消失
        BlackCancel,     // 不允许遮罩下面控件点击，背景黑色半透明，点击遮罩消失
        GradientCancel   // 不允许遮罩下面控件点击，背景渐变半透明，点击遮罩消失
    }
    //加载中提示框
    FP.showWithStatus(mContext,"加载中...");
    //加载中使用自定义
    FP.showWithStatus(mContext,"加载中...", FP.FProgressHUDMaskType.Black);
    //提示框
    FP.showInfoWithStatus(mContext,"没有检测到网络!");
    //提示框自定义
    FP.showInfoWithStatus(mContext,"没有检测到网络!", FP.FProgressHUDMaskType.Black);
    //加载成功显示的视图
    FP.showSuccessWithStatus(mContext,"加载成功!");
    //使用自定义
    FP.showSuccessWithStatus(mContext,"加载成功!", FP.FProgressHUDMaskType.Black);
    //加载失败显示的视图
    FP.showErrorWithStatus(mContext,"加载失败,网络错误!");
    //使用自定义
    FP.showErrorWithStatus(mContext,"加载失败,网络错误!", FP.FProgressHUDMaskType.Black);
```