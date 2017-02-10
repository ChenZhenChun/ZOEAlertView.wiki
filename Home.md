## ZOEAlertView 是直接继承UIView 模仿UIAlertView的实现效果而自定义的控件。
### 主要自定义了以下的功能：
1. 支持title、message、操作按钮文字大小的修改
1. 支持title、message、操作按钮文字颜色的修改
1. 支持message行间距的设置

ps：看见很多自定义alertView使用了单例，ZOEAlertView没有使用单例，是因为考虑到如果同时弹出两个或者更多的弹窗时，需要保留每个弹窗的内容，而不是直接覆盖（可能被覆盖的弹窗内容非常的重要）。同时也借鉴了UIAlertView的效果，在window上有多个alertView的时候，界面只保留最后面show出来的view，当dismiss一个alertView的时候把上一个alertView显示出来。我觉得这样的效果比较符合实际。

使用方法和UIAlertView相同，不同的是ZOEAlertView没有使用代理，而是使用了Block回调点击事件。