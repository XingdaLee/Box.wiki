# Box
> 基于ReactNative

##模块简介

### wangyi

[查看图片](./images/wangyi.png)

**主要技术**

*Text组件（p102）*

* `onPress:`* 手指按下时触摸事件
* `numberOfLines:` 属性值是数字，超过用省略号表示
* `onLayout:` 属性是值，用于获取该元素布局的位置和大小

### navigator

[查看列表页](./images/detail.png) [查看详情页](./images/detail2.png)

**主要技术**

*1. NavigatorIOS组件(p109)*

* `barTintColor:` 导航条的背景颜色

* `initialRoute:` 初始化路由（路由对象如下）

```
{
  component:function, //加载的视图组件
  title:string, //当前视图标题
  passProps:object, //传递的数据
  backButtonIcon:Image.propTypes.source, //后退按钮图标
  backButtonTitle:string, //后退按钮标题
  leftButtonIcon:Image.propTypes.source, //左边按钮图标
  leftButtonTitle:string, //左边按钮标题
  onLeftButtonPress:function, //左边按钮点击事件
  rightButtonIcon:Image.propTypes.source, //右边按钮图标
  rightButtonTitle:string, //右边按钮标题
  onRightButtonPress:function, //右边按钮点击事件
  wrapperStyle:[object Objrct] //包裹样式
}
```
* `itemWrapperStyle:` 为每一项定制样式，例如设置每个页面的背景颜色

* `navigationBarHidden:` 当true时，隐藏导航栏

* `shadowHidden:` 布尔值，是否隐藏阴影

* `tintColor:` 导航栏上按钮的颜色设置

* `titleTextColor:` 导航栏上字体的颜色

* `translucent:` 布尔值，导航栏是否半透明

组件切换视图的时候，navigator会作为一个属性对象被传递。可以通过this.props.navigator获取navigator对象，它可以控制路由的跳转和
组件的加载。navigator对象的主要方法如下：

* `push(route):` 加载一个新的页面（视图或者路由）并且路由到该页面

* `pop():` 返回上一个页面

* `popN(n):` 一次性返回N个页面，当N=1时，和pop()一样

* `replace(route):` 替换当前路由

* `replacePrevious(route):` 替换前一个页面的视图并且回退过去

* `resetTo(route):` 取代最顶层的路由并且回退过去

* `popToTop():` 回到最上层视图

*****

###联系我：

我的[个人网站](http://www.lixingda.cn/)

```
Email:lixingda2012#foxmail.com

```
Have fun!
