[TOC]

## 1.概述
微信小程序直播推流SDK是适用于微信小程序平台的云直播SDK，使用此SDK可以与CC视频云直播服务进行对接，在微信小程序端使用CC视频的直播推流功能。

### 1.1 功能特性

|            功能                            | 描述      |
| :--------------------------------------- | :------- |
| 视频推流	 | 支持视频推流	 |
|聊天| 支持在直播中进行聊天|
| 美颜	 | 支持美颜功能|
|自定义清晰度|支持设置标清和高清直播|
|横竖屏|支持手机横屏或竖屏模式直播|
| 前后摄像头切换|	支持手机前后摄像头切换直播|
|获取在线人数|	支持获取直播间在线人数|

### 1.2 阅读对象
本文档为技术文档，需要阅读者：
* 具备基本的微信小程序发能力
* 准备接入CC视频的直播SDK观看功能
* 对CC云直播产品使用方法有基础的了解，[使用帮助地址](http://doc.bokecc.com/live/manual/introduction/)。
* 微信公众平台：[https://mp.weixin.qq.com/](https://mp.weixin.qq.com/)
* 微信公众平台小程序开发文档：[https://developers.weixin.qq.com/miniprogram/dev/quickstart/basic/getting-started.html](https://developers.weixin.qq.com/miniprogram/dev/quickstart/basic/getting-started.html)

## 2.开发准备

### 2.1 开发环境
* 微信开发者工具: 微信小程序开发IDE
* 微信公众平台小程序开发者账号: 开发账号

### 2.2 开发配置
微信小程序直播推流SDK中使用了live-pusher组件，需要开启小程序的“实时播放音视频流”、“实时录制音视频流”功能，登陆微信公众平台小程序开发平台 - 设置 - 接口设置 - 开启实时播放音视频流、实时录制音视频流。

### 2.3 配置服务器域名

登陆微信公众平台小程序开发平台 - 设置 - 开发者设置 - 服务器域名 - 配置服务器信息
```
request合法域名
https://view.csslcloud.net
https://zeus.csslcloud.net
https://sslhls-ws1.csslcloud.net
https://stream-ali1.csslcloud.net
https://hls-ws1.csslcloud.net
https://sio-1.csslcloud.net
socket合法域名	
wss://io-cc1.csslcloud.net
wss://io-cc2.csslcloud.net
wss://io-231.csslcloud.net
wss://sio-1.csslcloud.net
wss://sio-2.csslcloud.net
wss://sio-3.csslcloud.net
wss://sio-4.csslcloud.net
```

### 3.快速集成

微信小程序直播推流SDK以小程序插件的形式提供接口服务，无需下载安装。
微信小程序插件使用参考：[https://developers.weixin.qq.com/miniprogram/dev/framework/plugin/using.html](https://developers.weixin.qq.com/miniprogram/dev/framework/plugin/using.html)

### 3.1 添加插件

登陆微信公众平台小程序开发平台 - 设置 - 第三方服务 - 插件管理 - 添加插件 - 搜素：(插件名称：cclive)或(appid：wx245c121cc7c4028d) - 添加

### 3.2 引入插件代码包

app.json文件中加入plugins字段
```json
{
  "pages": [
    "pages/live/live",
    "pages/publisher/publisher"
  ],
  "window": { 
  },
  "plugins": {
    "ccsdk": {
      "version": "1.0.7",
      "provider": "wx245c121cc7c4028d"
    }
  }
}
```
version：由于文档更新局限性，插件版本请使用最新版本，登陆微信公众平台小程序开发平台 - 设置 - 第三方服务 - 插件管理 - cclive - 详情 - 基本信息 - 更新记录，查询插件最新版本。

### 3.3 使用插件的 js 接口

在js文件中引入ccsdk模块，ccsdk直播推流的方法和事件在publisher对象中，使用ccsdk.publisher.init方法初始化直播推流。
```javascript
var ccsdk = requirePlugin('ccsdk');
cc.publisher.init({
      userId: userId,
      roomId: roomId,
      userName: name,
      password: passWord,
      wx: wx,
      success: function (res) {
        console.log('登录成功回掉', res);
      },
      fail: function (res) {
        console.log('登录失败回掉', res);
      }
    });
```
参数说明：

|       参数     |       说明      |
| :------------- | :-------------  |
| userId	 | 用户 id |
| roomId         | 直播间id |
| userName	 | 用户名称 |
| password	 | 需要密码验证方式时 |
| wx             |微信全局对象|
| success |初始化成功回掉函数，可选|
| fail |初始化失败回掉函数，可选|

### 3.4 配置直播模块

在wxml中创建live-pusher组件，id为publisher，src的值绑定为publisherUrl。
```html
<live-pusher id="publisher" src="{{publisherUrl}}" mode="HD"/>
```

在js文件data对象中添加publisherUrl属性，在onLoad中调用cc.publisher.configLivePublisher(this)方法配置live-pusher组件
```javascript
var ccsdk = requirePlugin('ccsdk');
Page({
  data: {
    //live-pusher直播推流地址
    publisherUrl: ''
  },
  onLoad: function () {
    //返回live-pusher实例
    this.ctx = cc.publisher.configLivePublisher(this);
  },
})
```

当用户调用ccsdk.publisher.init初始化完成，ccsdk会将观看直播链接赋值给publisherUrl，并根据id="publisher"返回live-pusher实例。
live-pusher组件的原生属性，事件，方法等功能均可正常使用，参考微信小程序文档：[https://developers.weixin.qq.com/miniprogram/dev/component/live-pusher.html](https://developers.weixin.qq.com/miniprogram/dev/component/live-pusher.html)
（如原生方法与ccsdk方法重复，推荐使用ccsdk封装的方法，避免兼容问题）

### 3.5 开始推流

调用cc.publisher.liveStart方法开始推流。
```javascript
cc.publisher.liveStart({
      success: function (res) {
        console.log('开始直播成功回掉', res);
      },
      fail: function (res) {
        console.log('开始直播失败回掉', res);
      }
    });
```

### 3.6 cclive-publisher组件

* 为了简化用户开发，ccsdk-demo中将live-pusher组件封装成自定义组件，推荐用户使用cclive-publisher进行直播推流开发。
* 自定义组件使用方法：
1. 将components文件内容拷贝到小程序项目根目录
2. 在json文件中引入自定义组件
```json
{
  "usingComponents": {
    "cclive-publisher": "../../../components/publisher/cclive-publisher/cclive-publisher"
  }
}
```
3. 在wxml文件中创建cclive-publisher组件
```html
 <cclive-publisher ccwidth="640rpx" ccheight="600rpx" /> 
```
4. 至此就可以调用ccsdk.publisher.init方法初始化直播，调用ccsdk.publisher.liveStart方法开始推流

5. 自定义组件属性及事件

|       属性名     |     类型     |          默认值        |        说明         |
| :------------- | :-------------  | :-------------  | :-------------  |
|muted|	Boolean|	false|	是否静音|
|orientation|	String	|vertical	|vertical，horizontal	|
|beauty|	Number	|0|	美颜|
|whiteness|	Number|	0	|美白|
|aspect	|String	|9:16|	宽高比，可选值有 3:4, 9:16|
|waitingImage|	String|	|	进入后台时推流的等待画面|
|ccwidth|String|100%|组件宽度|
|ccheight|String|100%|组件高度|
|ccpostion|String|absolute|定位|
|header|String|visible|是否显示主播昵称、在线人数，可选值 visible，hidden|
|chat|String|visible|是否显示聊天|
|control|String|visible|是否显示控制按钮组|
| bindstatechange| EventHandle||状态变化事件，detail = {code}|
|bindnetstatus|EventHandle||网络状态通知，detail = {info}|
|binderror	|EventHandle	||	渲染错误事件，detail = {errMsg, errCode}|
|bindSetCamera| EventHandle ||点击自定义组件切换摄像头时触发此事件 |
|bindSetSound| EventHandle ||点击自定义组件静音按钮时触发此事件 |
|bindSetBeauty| EventHandle ||点击自定义组件美颜按钮时触发此事件 |
|bindClose| EventHandle ||点击自定义组件关闭按钮时触发此事件 |

### 3.7 快速集成说明

完成上面的步骤后，基本上我们就能够使用CC的SDK进行推流了，也就基本完成了CC直播的核心功能的集成。后续在第4节会对CC直播推流SDK提供的其他的功能特性的使用做详细的说明。

## 4. 功能使用

大部分功能基于ccsdk自定义的cclive-publisher组件，如用户未使用cclive-publisher组件，请查阅微信小程序开发文档中的属性、事件、方法进行开发。

### 4.1 切换摄像头
```
DWPushSession pushSession = DWPushSession.getInstance();
pushSession.switchCamera();
```
### 4.2 开启/关闭闪光灯
```
DWPushSession pushSession = DWPushSession.getInstance();
pushSession.toggleFlashlight();
```

### 4.3 初始化音量
```
DWPushSession pushSession = DWPushSession.getInstance();
pushSession.setVolume(volume); 
```
### 4.4 初始化音量
```
DWPushSession pushSession = DWPushSession.getInstance();
pushSession.setBeautifulLevel(whiteLevel, skinLevel, pinkLevel):   
```
### 4.5 初始化水印
```
DWPushSession pushSession = DWPushSession.getInstance();
pushSession.setIcon(bitmap, rect);
```
### 4.6 初始化水印
```
DWPushSession pushSession = DWPushSession.getInstance();
pushSession.updateVolume(value);
```
### 4.7 推流过程中调节美颜级别
```
DWPushSession pushSession = DWPushSession.getInstance();
pushSession.updateBeautifulLevel(whiteLevel, skinLevel, pinkLevel);
```
### 4.8 推流过程中更新水印
```
DWPushSession pushSession = DWPushSession.getInstance();
pushSession.updateIcon(bitmap, rect);
```
### 4.9 发送公聊
```
DWPushSession pushSession = DWPushSession.getInstance();
pushSession.sendChatMsgToAll(msg);
```
### 4.10 发送私聊
```
DWPushSession pushSession = DWPushSession.getInstance();
pushSession.sendMsgToOne(userId, userName, msg);
```
### 4.11 获取直播间人数
```
DWPushSession pushSession = DWPushSession.getInstance();
pushSession.getRoomUserCount()
```
### 4.12 参数设置
推流SDK支持相关的参数设置，包括：帧率，码率，横竖屏，前后摄像头、美颜、推流节点。
```
DWPushConfig pushConfig = new DWPushConfig.DWPushConfigBuilder().
    fps(mFpsCurrentValue).   // 帧率设置
    bitrate(mBitrateCurrentValue).  // 码率设置
    orientation(mOrientationIndex).  // 横竖屏
    cameraType(mCameraTypeIndex).   // 前后摄像头
    beauty(mUseBeauty).  // 美颜
    rtmpNodeIndex(mRecommendIndex).  // 推流节点
    build();
```

## 5.API查询
// TODO 需要替换
https://github.com/CCVideo/Live_Android_Push_SDK/blob/master/Android_push_sdk.html

## 6.Q&A
### 6.1 推荐权限声明
```
......
<uses-permission android:name="android.permission.CAMERA"/>
<uses-permission android:name="android.permission.RECORD_AUDIO"/>
<uses-permission android:name="android.permission.WAKE_LOCK"/>
<uses-permission android:name="ANDROID.PERMISSION.VIBRATE"/>
<uses-permission android:name="android.permission.FLASHLIGHT"/>
<uses-permission android:name="android.permission.RECORD_AUDIO"/>
<uses-permission android:name="android.permission.MODIFY_AUDIO_SETTINGS"/>
<uses-feature
    android:name="android.hardware.camera"
    android:required="true"/>
<uses-feature android:name="android.hardware.camera.autofocus"/>
......
```