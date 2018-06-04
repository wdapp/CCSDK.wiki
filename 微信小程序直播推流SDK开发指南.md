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
首先，需要下载最新版本的SDK，下载地址为：[Live_Android_Push_SDK](https://github.com/CCVideo/Live_Android_Push_SDK)。

### 3.1 导入jar
|            名称                            | 描述      |
| :--------------------------------------- | :------- |
| dwpush.jar	 | CC直播推流核心jar包	 |

### 3.2 导入so
|            名称                            | 描述      |
| :--------------------------------------- | :------- |
|libdwrtmp.so|推流依赖native库|

### 3.3 配置依赖库
修改 build.gradle，打开您的工程目录下的 build.gradle，确保已经添加了如下依赖：
```
compile 'com.squareup.okhttp3:okhttp:3.8.1'
compile('io.socket:socket.io-client:0.8.3') {
    exclude group: 'org.json', module: 'json'
}
```
### 3.4 初始化SDK
在DWApplication的onCreate方法里面执行推流初始化方法：
```
// 参数为：上下文 日志输出标记 是否使用https
DWPushEngine.init(this, true, true);
```
### 3.5 创建推流配置
```
DWPushConfig pushConfig = new DWPushConfig.DWPushConfigBuilder().
    fps(mFpsCurrentValue).
    bitrate(mBitrateCurrentValue).
    orientation(mOrientationIndex).
    cameraType(mCameraTypeIndex).
    beauty(mUseBeauty).
    rtmpNodeIndex(mRecommendIndex).
    build();
```
### 3.6 设置预览展示控件
```xml
<com.bokecc.sdk.mobile.push.view.DWTextureView
    android:id="@+id/id_push_gl_surface"
    android:layout_width="match_parent"
    android:layout_height="match_parent"/>
```
### 3.7 登录推流直播间
```
DWPushSession pushSession = DWPushSession.getInstance(); 
// 登录直播间，监听登录成功后，跳转到推流页面
pushSession.login(userId, roomId, username, password, onLoginStatusListener); 
```

### 3.8 设置推流预览控件并开始预览
```
DWPushSession mPreviewSession = DWPushSession.getInstance(); 
mPreviewSession.setTextureView(mTextureView);
mPreviewSession.preview(mPushConfig);
```

### 3.9 开始推流
```
DWPushSession pushSession = DWPushSession.getInstance();
pushSession.start(mActivity, pushConfig, dwOnPushStatusListener):
```

### 3.10 生命周期管理
DWPushSession与Activity的生命周期进行统一管理,如下：
```
@Override
protected void onResume() {
    super.onResume();
    mPushSession.onResume();
}
​
@Override
protected void onPause() {
    super.onPause();
    mPushSession.onPause();
}

​@Override
public void stop() {
    super.stop();
    mPushSession.stop();
}

@Override
protected void onDestroy() {
    super.onDestroy();
    mPushSession.onDestory();
}
```

### 3.11 快速集成说明
完成上面的步骤后，基本上我们就能够使用CC的SDK进行推流了，也就基本完成了CC直播的核心功能的集成。后续在第4节会对CC直播推流SDK提供的其他的功能特性的使用做详细的说明。

## 4. 功能使用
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



