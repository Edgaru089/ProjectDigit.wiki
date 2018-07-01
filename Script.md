## The DigitScript (???)

### 脚本语句

1. defval (dv)

定义一个或多个变量，
变量名称之间用逗号隔开。

语句格式：defval <变量名称> [,变量名称...]

2. mode

显式标记当前函数定义模式。
默认情况下为 func 函数式模式。

- expr 表达式模式：函数由表达式和函数式混合书写
- func 函数式模式：函数由单一的函数式书写

语句格式：mode <func|expr>

3. deffunc (df)

定义一个函数。

语句格式：deffunc <函数名> = <函数定义式>

4. displayfunc (dpf)

绘制一个函数的图像，一个函数只能绘制一次。

变量模式：
- 数值：采用一个确定，不会改变的数值
- xcoord：与横坐标保持一致
- setval：可以在显示界面中动态调整

语句格式：displayfunc y=<函数名> w[here] <变量名>=<一个数值|xcoord|setval> [,...]

5. clear

清除当前脚本中的全部内容，一般用于程序中即时输入。

[关于表达式的更多信息](https://github.com/Edgaru089/ProjectDigit/wiki/Expression)