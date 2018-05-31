[TOC]
## 1.概述
Android Live SDK 是适用于Android平台的云直播SDK，使用此SDK可以与CC视频云服务进行对接，在Android端使用CC视频的直播观看功能。

### 1.1 功能特性
|            功能                            | 描述      |
| :--------------------------------------- | :------- |
| 视频	 | 支持直播视频播放	 |
| 文档 | 文档及ppt动画展示    |
|白板画笔|支持展示白板及画笔操作|
|聊天| 支持公聊和私聊模式|
| 问答	 | 支持公开问答和私密问答	|
|签到| 支持签到功能|
|抽奖| 支持抽奖功能|
|公告| 支持获取公告信息|
|问卷| 支持问卷功能|
|广播| 支持获取广播通知消息|
|答题卡|支持答题卡功能|
|线路切换|支持选择直播流线路	|
|音频模式	|直播时支持选择观看纯音频模式	|
|视频连麦|支持与讲师进行视频连麦|
|语音连麦|支持与讲师进行语音连麦|
|获取在线人数|支持获取直播间在线人数|

### 1.2 阅读对象
本文档为技术文档，需要阅读者：
* 具备基本的Android开发能力
* 准备接入CC视频的直播SDK观看功能
* 对CC云直播产品使用方法有基础的了解，[使用帮助地址](http://doc.bokecc.com/live/manual/introduction/)。

## 2.开发准备

### 2.1 开发环境
* Android Studio : Android 开发IDE
* Android SDK : Android 官方SDK

### 2.2 混淆配置
dwlivesdk.jar已经混淆过，如果需要对应用进行混淆，需要在混淆的配置文件增加如下代码，以防止SDK的二次混淆：
```
-keep public class com.bokecc.sdk.mobile.**{*;}
-keep public class tv.**{*;}
-keep public interface com.bokecc.sdk.mobile.**{*;}
-keep public class org.webrtc.**{*;}
```

## 3.快速集成

首先，需要下载最新版本的SDK，下载地址为：[Live_Android_Play_SDK](https://github.com/CCVideo/Live_Android_Play_SDK)

### 3.1 导入jar
|            名称                            | 描述      |
| :--------------------------------------- | :------- |
| dwlivesdk.jar	 | CC直播核心jar包	 |
|libjingle_peerconnection.jar|CC连麦核心jar包|



### 3.2 导入so
|            名称                            | 描述      |
| :--------------------------------------- | :------- |
|libijkffmpeg.so|视频播放依赖native库|
|libijkplayer.so|视频播放依赖native库|
|libijksdl.so|视频播放依赖native库|
|libjingle_peerconnection_so.so|连麦依赖native库|

### 3.3 配置依赖库

修改 build.gradle，打开您的工程目录下的 build.gradle，确保已经添加了如下依赖：
```gradle
compile 'com.squareup.okhttp3:okhttp:3.3.1'
compile('io.socket:socket.io-client:0.7.0') {
	exclude group: 'org.json', module: 'json'
}
```
### 3.4 登录直播间
直播观看核心类DwLive的实例，此类是单例模式的，获取的方式为DWLive.getInstance()。

下面是登录直播间的操作：
```java

// 创建登录信息
LoginInfo loginInfo = new LoginInfo();
loginInfo.setRoomId(roomId);
loginInfo.setUserId(userId);
loginInfo.setViewerName(viewerName);
loginInfo.setViewerToken(viewerToken);

DWLive.getInstance().setDWLiveLoginParams(new DWLiveLoginListener() {
    @Override
    public void onLogin(TemplateInfo templateInfo, Viewer viewer, RoomInfo roomInfo, PublishInfo publishInfo) {
        //TODO 登录成功了，跳转到直播播放页面
    }

    @Override
    public void onException(final DWLiveException e) {
        // TODO 登录失败，添加告知用户登录失败的逻辑
    }
}, loginInfo);  // 设置登录直播间的参数

DWLive.getInstance().startLogin(); // 执行登录操作
```
### 3.5 设置视频和文档展示控件
设置视频展示控件布局：
```xml
<TextureView
    android:id="@+id/video_view"
    android:layout_width="match_parent"
    android:layout_height="match_parent" />
```
设置文档展示的控件布局：
```xml
<com.bokecc.sdk.mobile.live.widget.DocView
    android:id="@+id/doc_view"
    android:layout_width="match_parent"
    android:layout_height="match_parent" />
```
### 3.6 初始化播放器并设置播放参数
```java
// 设置Surface生命周期监听
video_view.setSurfaceTextureListener(this); 
// 初始化播放器
player = new DWLivePlayer(this); 
// 设置直播参数，分别为：DWLiveListener, Context, DocView, IjkMediaPlayer
dwLive.setDWLivePlayParams(this, this, doc_view, player); 
```
### 3.7 获取Surface并开始播放
下面是通过实现SurfaceTextureListener来
```java
@Override
public void onSurfaceTextureAvailable(SurfaceTexture surfaceTexture, int width, int height) {
    surface = new Surface(surfaceTexture); // 生成新的surface
    dwLive.start(surface); // 将surface传入，开始观看直播
}

@Override
public void onSurfaceTextureSizeChanged(SurfaceTexture surface, int width, int height) {

}

@Override
public boolean onSurfaceTextureDestroyed(SurfaceTexture surface) {
    surface = null;
    return false;
}

@Override
public void onSurfaceTextureUpdated(SurfaceTexture surface) {

}
```

### 3.8 快速集成说明
完成上面的步骤后，基本上我们就能够观看到直播间的视频画面和文档画面了，也就基本完成了CC直播的核心功能的集成，即观看视频和观看文档的功能。后续在第4节会对CC直播SDK提供的其他的功能特性的使用做详细的说明。

## 4.功能使用

功能使用时相关的核心类：DWLiveListener（直播回调接口类），DWLive（直播核心类）。

### 4.1 聊天功能

聊天功能分为公共聊天和私聊，聊天时主动调研的方法在DWLive类，相关方法如下：

* 发送公共聊天的方法：DWLive.sendPublicChatMsg(String publicChatMsg)。
* 发送私聊的方法：DWLive.sendPrivateChatMsg(String toUserId, String msg)。

聊天功能的核心回调类为DWLiveListener，相关的回调方法如下：

* 接收公共聊天对应的回调方法为：onPublicChatMessage(ChatMessage msg)，自己发的公共聊天数据和别人的公共聊天数据都是通过此接口回调回来。
* 接收别人私聊我的回调方法：onPrivateChat(PrivateChatInfo info)。
* 接收我私聊别人的回调方法：onPrivateChatSelf(PrivateChatInfo info)。
* 自己被禁言后，发出的聊天数据会从onSilenceUserChatMessage(ChatMessage msg)方法回调回来，而不会通过onPublicChatMessage(ChatMessage msg)回调。

### 4.2 问答功能
提问时主动调研的方法在DWLive类，相关方法如下：
* 发送问题的方法：DWLive.sendQuestionMsg(String question)。


问答功能的核心回调类为DWLiveListener，相关的回调方法如下：
* 接收问题的回调方法：onQuestion(Question question)，自己发送的问题和别人发送的问题都会从此接口回调回来。
* 收到问题发布的ID的回调方法：onPublishQuestion(String questionId)，此方法可以配合Question的isPublish字段使用。
* 收到回答的回调方法：onAnswer(Answer answer)。
### 4.3 签到功能
签到时主动调用的方法在DWLive类，相关方法如下：
* 签到的方法：DWLive.sendRollCall()。


签到功能的核心回调类为DWLiveListener，相关的回调方法如下：
* 收到签到事件的回调：onRollCall(int duration)。

### 4.4 抽奖功能
此功能为方法回调功能，相关类DWLiveListener，相关方法如下：
* 收到开始抽奖事件的回调：onStartLottery(String lotteryId)。
* 收到抽奖结果事件的回调：onLotteryResult(boolean isWin, String lotteryCode, String lotteryId, String winnerName)。
* 收到结束抽奖事件的回调：onStopLottery(String lotteryId)。

### 4.5 公告功能
此功能为方法回调功能，相关类DWLiveListener，相关方法如下：
* 收到公告的回调：onAnnouncement(boolean isRemove, String announcement)。

### 4.6 问卷功能
此功能为方法回调功能，相关类DWLiveListener，相关方法如下：
* 收到问卷发布的回调：onQuestionnairePublish(QuestionnaireInfo info)。
* 收到停止问卷的回调：onQuestionnaireStop(String questionnaireId)。
* 收到第三方问卷发布的回调：onExeternalQuestionnairePublish(String title, String externalUrl)。

### 4.7 广播功能

此功能为方法回调功能，相关类DWLiveListener，相关方法如下：
* 收到广播消息的回调：onBroadcastMsg(String msg)

### 4.8 答题卡功能（投票功能）

* 收到开始答题（投票）的回调：onVoteStart(int voteCount, int VoteType)。
* 收到结束答题（投票）的回调：onVoteStop()。
* 收到答题（投票）结果统计的回调：onVoteResult(JSONObject jsonObject)。

### 4.9 连麦功能
连麦时主动调用的方法都在DWLive类，相关方法如下：
* 设置连麦相关的参数：setRtcClientParameters(RtcClientListener rtcClientListener, SurfaceViewRenderer localRender, SurfaceViewRenderer remoteRender)
* 开始视频连麦：startRtcConnect()
* 开始音频连麦：startVoiceRTCConnect()
* 断开连麦：disConnectSpeak()
* 断开连麦申请：disConnectApplySpeak()
* 关闭摄像头，释放资源：closeCamera()
* 移除本地摄像头渲染：removeLocalRender()

连麦功能的核心回调类为RtcClient.RtcClientListener，相关的回调方法如下：
* 回调当前是否能够连麦：onAllowSpeakStatus(boolean isAllowSpeak)
* 回调主播端接通连麦,开始连麦：onEnterSpeak(String videoSize)
* 回调连麦断开：onDisconnectSpeak()
* 回调连麦异常：onSpeakError(Exception e)
* 回调摄像头打开：onCameraOpen(int width, int height)

### 4.10 音频模式
此功能为主动调用功能，调用的方法在DWLive，相关方法如下：
* 切换当前播放模式：changePlayMode(PlayMode playMode)

### 4.11 获取在线人数
此功能为方法回调功能，相关类DWLiveListener，相关方法如下：
* 在线人数：onUserCountMessage(int count)

## 5.API查询

https://github.com/renhui/Live_Android_Play_SDK/tree/master/CCLiveDoc

## 6.Q&A
### 6.1 网络库兼容的问题

建议一：
```gradle
compile 'com.squareup.okhttp3:okhttp:3.8.1'
compile('io.socket:socket.io-client:0.8.3') {
	exclude group: 'org.json', module: 'json'
}
```

建议二：
```gradle
compile 'com.squareup.okhttp3:okhttp:3.3.1'
compile('io.socket:socket.io-client:0.7.0') {
	exclude group: 'org.json', module: 'json'
}
```
目前推荐建议一的版本，建议二目前是Demo使用的版本，比较老。<br>
由于需要和服务端兼容，目前支持的io.sokcet版本最高是0.8.3。

### 6.2 视频和文档区域交换

切换的时候基本的思路是：
```
liveTopLayout.removeView(playerContainer); // 从原父容器移除（先）
liveInfosLayout.addView(playerContainer); // 添加到新的父容器（后）
```

上面那个是视频展示控件移出移入的方式，文档区域同理。如果不做其他处理，每次切换都会重新加载，为了防止重新加载，需要控制suface的生命周期里面的一些逻辑：

```
@Override
public void onSurfaceTextureAvailable(SurfaceTexture surfaceTexture, int i, int i1) {
    surface = new Surface(surfaceTexture);
    if (player.isPlaying()) {
        player.setSurface(surface);
    } else {
        dwLive.start(surface);
    }
}
```












