# Box
> 基于ReactNative

##模块简介

### wangyi

[查看效果图](./images/wangyi.png)

**主要技术**

*Text组件（p102）:*

* `onPress:`* 手指按下时触摸事件
* `numberOfLines:` 属性值是数字，超过用省略号表示
* `onLayout:` 属性是值，用于获取该元素布局的位置和大小

### navigator

[查看列表页](./images/detail.png) [查看详情页](./images/detail2.png)

**主要技术**

*NavigatorIOS组件(p109):*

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

## AlertIOS

[查看效果图](./images/alertIos.png)

**主要技术**

*AlertIOS:*

* `alert(title,message,buttons):` 普通对话框，其中butons是数组

* `prompt(title,value,buttons):` 输入对话框，其中butons是数组

buttons的形式：

```
  [
    {
      text:"按钮显示的字符串",
      onPress:function(){
        //事件
      }
    }
  ]
```

## ActionSheetIOS

[查看效果图](./images/ActionSheetIOS.png)

**主要技术**

*ActionSheetIOS:*

* `showActionSheetWithOptions(options,callback):` 弹出分类菜单（如拨打电话和发送短信等),options可以是数组

* `showShareActionSheetWithOptions(options,failureCallback,successCallback):` 分享弹出窗（如邮件分享和copy）；
主要用于分享url，`options` 是一个对象，`failureCallback` 失败的回调函数，`successCallback`回调成功的函数

## PixelRatio

[查看效果图](./images/PixelRatio.png)

**主要技术**

*PixelRatio:*

* `get():` 获取像素密度

```
PixelRatio.get()===2
  iphone 4,4s
  iphone 5,5c,5s
  iphone 6

PixelRatio.get()===3
  iphone6 Plus

......
```

* `getPixelSizeForLayoutSize(number):` 获取一个布局元素的像素大小，返回值是一个四舍五入的整型

```
function getPixelSizeForLayoutSize(layoutSize){
  return Math.round(layoutSize * PixelRatio.get());
}
```

* `getFontScale():` 获取字体比例，只支持安卓，ios是默认的像素密度

```
function getFontScale(){
  return Dimensions.get('window').fontScale || PixelRatio.get();
}
```

* `自适应图片`

希望图片可以在普通和高清的设备上都能用，需要获取图片的真实像素，可以使用`PixelRatio.getPixelSizeForLayoutSize`来实现，
即：Math.round(layoutSize * PixelRatio.get())，如下面的示例代码，根据自己的需要来修改：

```
var image=getImage({
    width:PixelRatio.getPixelSizeForLayoutSize(300),
    height:PixelRatio.getPixelSizeForLayoutSize(200),
})
```
##StatusBarIOS

> StatusBarIOS已经过时了，目前使用StatusBar来代替

###old(StatusBarIOS):

* `setStyle(style,animated):` (old)设置状态栏的样式,style是字符串，参数是`default`和`light-content`，animated可选参数,true为有动画，false反之

* `setHidden(hidden,animated):` 隐藏状态栏（时间，wifi等顶部那一栏）,true为隐藏，false反之。nimated可选参数,true为有动画，false反之

* `setNetworkActivityIndicatorVisible(visible):` boolean类型，true显示wifi旁边的小圈圈，false反之

```
// StatusBarIOS.setStyle('light-content');
StatusBarIOS.setStyle('default',true);
StatusBarIOS.setNetworkActivityIndicatorVisible(true);
StatusBarIOS.setHidden(false);

```

###new(StatusBar),推荐使用:

* `setBarStyle(style,animated):` 参数含义同setStyle

```
// StatusBar.setBarStyle('light-content');
StatusBar.setBarStyle('default',true);
StatusBar.setNetworkActivityIndicatorVisible(true);
StatusBar.setHidden(false);

```

##NetInfo

* `isConnected:` 网络是否连接

* `fetch():` 获取当前网络状态

* `addEventListener(eventName,handler):` 添加事件监听

* `removeEventListener(eventName,handler):` 删除事件监听

其中，网络状态主要有一下的几个类型：

* `none:` 离线

* `wifi:` WIFI在线

* `cell:` 3G,WiMax或者LTE

* `unknown:` 错误情况，网络状态未知

```

// 获取连接类型
NetInfo.fetch().done(function(reachability){
  // reachability==wifi
  alert("当前网络状态:"+ reachability);
});
// 获取是否连接
NetInfo.isConnected.fetch().done(function(isConnected){
  if(isConnected===true){
    alert('获取是否连接: 已连接');
  }else {
    alert('获取是否连接: 未连接');
  }
});
// 添加网络状态变化监听
NetInfo.addEventListener('change',function(reachability){
  alert('网络状态变化监听:' + reachability);
});

// 监听获取是否连接
NetInfo.isConnected.addEventListener('change',function(isConnected){
  alert('监听获取是否连接:' + isConnected);
});

```

##CameraRoll

* `警告：CameraRoll.saveImageWithTag(tag, success, error) is deprecated.  Use the returned Promise instead`

应该把：

```
CameraRoll.getPhotos(fetchParams,function(data){
  //doing...
},function(){
  alert('获取照片失败');
});

```

改为：

```
CameraRoll.getPhotos(fetchParams).done(function(data){
  //doing...
},function(){
  alert('获取照片失败');
});

```

saveImageWithTag同理

##Swiper

* `showsButtons:` 默认false，为true时显示左右滑动的提示按钮

* `horizontal:` 默认true，为false时竖排滑动

* `loop:` 默认true，为false时不循环滑动

* `autoplay:` 默认false,为true时自动轮播

* `height:` 默认全屏，如果设置为height={200}时，会缩小容器高度

详情：https://github.com/leecade/react-native-swiper

# 其他

## CSS:
backgroundColor: 'transparent'透明色

var onePT=1/PixelRatio.get();获取最小线宽

flexDirection:主轴与行内轴方向作为默认的书写模式。即横向从左到右排列（左对齐）

flex:1所有灵活的项目都带有相同的长度，忽略它们的内容

opacity: 0.7 属性设置元素的不透明级别

## React:

Image的属性： * `resizeMode`

```
// resizeMode="contain"
cover:等比拉伸

stretch:保持原有大小

contain:图片自适应所在容器中

```

numberOfLines标题最多显示两行.多的用省略号表示

onEndEditing编辑结束时调用

returnKeyType虚拟键盘上显示的相应文字，如显示default、go、google、search、send等

加载本地图片：source={require('./images/meinv.jpg')}

onRightButtonPress点击事件

TabBarIOS会自动将图片进行颜色处理，不用管原来的图片是什么颜色

使用外链：source={{uri:'http://vczero.github.io/ctrip/star_page.jpg'}}/>

activeOpacity:触摸时透明度的设置

underlayColor:点击时背景阴影效果的背景颜色

onShowUnderlay:出现背景阴影时触发该事件

onHideUnderlay:隐藏背景阴影时触发该事件

activeOpacity:触摸时透明度的设置

TouchableOpacity只有一个activeOpacity属性

访问外网：source={{uri: "http://hao123.com"}}

访问其他html:source={require('./helloworld.html')}

访问本页面的html:source=source={{html:HTML}}

injectedJavaScript注入js代码

##生命周期

componentWillMount 组件出现前 就是dom还没有渲染到html文档里面

componentDidMount 组件渲染完成 已经出现在dom文档里

可以再各个周期实现特定的操作

*****

###联系我：

我的[个人网站](http://www.lixingda.cn/)

```
email:lixingda2012#foxmail.com

```
Have fun!
