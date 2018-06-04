[TOC]
## 1.概述
微信小程序 Live SDK 是适用于微信小程序平台的云直播SDK，使用此SDK可以与CC视频云服务进行对接，在Web端使用CC视频的直播观看功能。

### 1.1 功能特性
|            功能                            | 描述      |
| :--------------------------------------- | :------- |
| 视频	 | 支持直播视频播放	 |
| 文档 | 文档及ppt动画展示    |
|聊天| 支持公聊和私聊模式|
| 问答	 | 支持公开问答和私密问答	|
|公告| 支持获取公告信息|
|线路切换|支持选择直播流线路	|
|音频模式	|直播时支持选择观看纯音频模式	|
|获取在线人数|支持获取直播间在线人数|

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
微信小程序直播观看SDK中使用了live-pusher组建和live-player组建，需要开启小程序的“实时播放音视频流”、“实时录制音视频流”功能，登陆微信公众平台小程序开发平台 - 设置 - 接口设置 - 开启实时播放音视频流、实时录制音视频流。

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

## 3.快速集成

微信小程序直播观看SDK以小程序插件的形式提供接口服务。

### 3.1 添加插件

登陆微信公众平台小程序开发平台 - 设置 - 第三方服务 - 插件管理 - 添加插件 - 搜素：cclive或(appid：wx245c121cc7c4028d) - 添加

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
      "version": "1.0.5",
      "provider": "wx245c121cc7c4028d"
    }
  }
}
```

### 3.3 使用插件的 js 接口

在js文件中引入ccsdk模块，ccsdk观看直播的方法和事件在live对象中，使用ccsdk.live.init方法初始化观看直播。
```javascript
var ccsdk = requirePlugin('ccsdk');
 ccsdk.live.init({
      userId: userId,
      roomId: roomId,
      userName: userName,
      password: password,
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
| userid	 | 用户 id，不可为空 |
| roomid         | 直播间id，不可为空 |
| viewername	 | 用户名称，可为空 |
| viewertoken	 | 需要密码验证方式时，可为空 |
| forcibly       | 自定义UA参数，配合接口验证使用，可为空 |

### 3.3 配置视频模块

在js文件data对象中添加PlayerUrl属性，在onLoad中调用ccsdk.live.configLivePlayer(this)
```javascript
var ccsdk = requirePlugin('ccsdk');
Page({
  data: {
    //live-player观看直播地址
    playerUrl: ''
  },
  onLoad: function () {
    //返回live-player实例
    this.ctx = ccsdk.live.configLivePlayer(this);
  },
})
```

在wxml中创建live-player组件，id为player，src绑定playerUrl的值。
```html
<live-player id="player" src="{{playerUrl}}" mode="live" autoplay/>
```

当用户调用ccsdk.live.init初始化完成，ccsdk会将观看直播链接赋值给playerUrl，并根据id="player"返回live-player实例。

### 3.4 文档模块

调用ccsdk.live.on监听page_change事件，获得文档地址。
```javascript
//文档翻页事件
ccsdk.live.on('page_change', function (data) {
  console.log('page_change', data);
  self.setData({
    pageUrl: data.value.url
  });
});
```

将文档地址绑定到image组件,当推流端翻页时，即可观看文档。
```html
<image src="{{pageUrl}}"></image>
```

### 3.5 快速集成说明
完成上面的步骤后，基本上我们就能够观看到直播间的视频画面和文档画面了，也就基本完成了CC直播的核心功能的集成，即观看视频和观看文档的功能。后续在第4节会对CC直播SDK提供的其他的功能特性的使用做详细的说明。

## 4.功能使用

功能使用时相关的核心类：ccsdk.live（观看直播核心对象），ccsdk.live.on（观看直播事件方法）。

### 4.1 聊天功能

聊天功能分为公共聊天和私聊，聊天时主动调用的方法在ccsdk.live对象上，相关方法如下：

|       API     |       说明      |
| :------------- | :-------------  |
| sendPublicChatMsg(msg)	 | 发送公聊，msg:消息内容，聊天信息必须是字符串并小于300字且不能为空。 |
| sendPrivateChatMsg(touserid,tousername,msg) | 发送私聊， touserid:接收者的viewerid，tousername:接收者的viewername，msg:消息内容 |

聊天功能的核心回调事件，相关的回调方法如下：

收到公聊和自己发送的公聊
```javascript
cc.live.on("chat_message",function(data){
    //console.log(data);
    //{
    //   "userid": "4ccd73b2fb1a4b63be1043b6c4c225dc", // 发送者id
    //   "username": "name",   // 发送者名字
    //   "userrole": "student",   // 发送者身份
    //   "useravatar": "img",   // 发送者头像
    //   "msg": "rrr",   // 消息内容
    //   "time": "16:45:08",   // 发送时间
    //   "usercustommark": ""  // 聊天自定义参数
    // }
})
```

收到自己发送的私聊，如果用户被禁言可以通过此方法接收自己发送的聊天信息
```javascript
cc.live.on("private_chat_self",function(data){
    //console.log(data);
    //{
    //   "fromuserid": "7a4715874d504b8db78cb5b77d66b8c8",  // 发送者id
    //   "fromusername": "name",   // 发送者名字
    //   "touserid": "33ed40d2d7b746919219789733b5bdd4",  // 接收者id
    //   "tousername": "第三方士大夫",   // 接收者名字
    //   "msg": "发反反复复",   // 消息内容
    //   "time": "17:22:15"   // 发送时间
    //}
}
```

收到私聊回复
```javascript
cc.live.on("private_chat",function(data){
    //console.log(data);
    //{
    //   "fromuserid": "33ed40d2d7b746919219789733b5bdd4",  // 发送者id
    //   "fromusername": "第三方士夫",  // 发送者名字
    //   "fromuserrole": "student",   // 发送者身份
    //   "touserid": "7a4715874d504b8db78cb5b77d66b8c8",  // 接收者id
    //   "tousername": "name",   // 接收者名字
    //   "msg": "阿斯蒂芬",   // 消息内容
    //   "time": "17:26:24"  // 发送时间
    // }
}
```

### 4.2 问答功能

提问时主动调用的方法在ccsdk.live对象中，相关方法如下：

|       API     |       说明      |
| :------------- | :-------------  |
| sendQuestionMsg(content)|发送问题，content:消息内容|

问答功能的核心回调事件，相关的回调方法如下：

自己发送的问题和别人发送的问题都会从此接口回调回来。
```javascript
cc.live.on("question",function(data){
    //console.log(data);
    // {
    //     "action":"question",  // 提问
    //     "time":-1,
    //     "value":
    //     {
    //         "userId":"C783F0F7CB77E1F3",  // 提问者id
    //         "userName":"name",   // 提问者名字
    //         "content":"123145",  // 提问内容
    //         "userAvatar":"img",     // 提问者头像
    //         "id":"1B5BBA4826FFE337"   // 问题id
    //     }
    // }
}
```

收到回答
```javascript
cc.live.on("answer",function(data){
    //console.log(data);
    //{
    //    "action":"answer",   // 回答
    //    "time":-1,
    //    "value":
    //    {
    //        "content":"ghghjgug",   // 回答内容
    //        "isPrivate":0,    // 是否仅提问者可见
    //        "questionId":"1B5BBA4826FFE337",   // 问题id
    //        "questionUserId":"C783F0F7CB77E1F3",   // 提问者id
    //        "userId":"ebadb3d414c3471786d095c93bab8cb5",  // 回答者id
    //        "userName":"www",   // 回答者名字
    //        "userAvatar":"img",    // 回答者头像
    //        "userRole":"publisher"   // 回答者身份
    //    }
    //}
}
```

客户端发布问题回掉事件
```javascript
cc.live.on("publish_question",function(data){
    //console.log(data);
    //{
    //   "action": "publish_question",
    //   "time": 0,
    //   "value":
    //   {
    //     "questionId": "4F80FC9C1CB96F5D"//问题id
    //   }
    //}
}
```

### 4.3 公告功能

此功能为方法回调功能，相关对象ccsdk.live，相关方法如下：

//开始直播后显示公告
```javascript
cc.live.on("announcement_info",function(data){
    //console.log(data);
}
```

//发布和修改公告
```javascript
cc.live.on("announcement",function(data){
    //console.log(data);
    //{
    //    action: "release",
    //    announcement: "sdfads1啊"//公告
    //}
}
```

//删除公告
```javascript
cc.live.on("announcement",function(data){
    //console.log(data);
}
```

### 4.4 音频模式

此功能为主动调用功能，调用的方法在ccsdk.live对象中，相关方法如下：

|       API     |       说明      |
| :------------- | :-------------  |
|streamMode(mode)| video切换到视频模式，audio只听音频|

### 4.11 获取在线人数

此功能为方法回调功能，相关对象ccsdk.live，相关方法如下：

```javascript
cc.live.on("room_user_count",function(data){
    //console.log(data);
}
```


## 5.更多相关API查询及关键代码示例和返回值说明

### 5.1 主动调用 API

|       API     |       说明      |
| :------------- | :-------------  |
|sendPublicChatMsg(msg)|发送公聊，msg:消息内容|
|sendPrivateChatMsg(touserid,tousername,msg)|发送私聊， |touserid:接收者的viewerid，tousername:接收者的viewername，msg:消息内容
|sendQuestionMsg(msg)|发送问题，msg:消息内容|
|barrage(msg, color)|发送弹幕，color为十六进制颜色值(0xffffff)，仅支持PC端|
|getLine()|获取线路|
|changeLine(num)|切换线路，num: getLine返回的值(0,1)|
|onlyAudio()|只听音频|
|setSound(num)|音量调节，num: 0-1|
|answerRollcall(rid, pid)|签到，rid:rollcallId，pid:publisherId|
|replyVote(voteid, option, pid)|答题，voteid:voteId，option:答题选项，pid:publisherId|
|docBarrage(msg, color)|文档弹幕，color为十六进制颜色值(0xffffff)，仅支持PC端|
|openBarrage(true/false)|弹幕开关，仅支持PC端|
|showControl(true/false)|控制条显示隐藏|
|requestInteraction|请求语音互动|
|hangupInteraction|挂断双向视频|
|enterInteractionRoom|进入互动房间|
|sendInteractionMessage|发送互动信息|
|docAdapt(true/false)|文档自适应，默认为false关闭自适应，仅支持PC端|
|showMarquee|视频显示跑马灯，仅支持PC端|
|showMarqueeDoc|文档显示跑马灯，仅支持PC端|
|logout|退出|
|playerBackgroundImageUri|获取播放器自定义背景图片|
|playerBackgroundHint|获取播放器自定义提示语|
|liveCountdown|直播倒计时|
|getPublishingQuestionnaire|直播中获取问卷|

### 5.2 直播响应事件 API

|       API     |       说明      |
| :------------- | :-------------  |
|onLiveStart|开始直播|
|onLiveEnd|停止直播|
|onUserCountMessage|在线人数|
|onPublicChatMessage|收到公聊|
|onPrivateChatMessage|收到私聊|
|onPrivateAnswer|收到私聊回复|
|onQuestion|收到提问|
|onAnswer|收到回答|
|onInformation|收到通知|
|onKickOut|踢出|
|onAnnouncementShow|开始直播后显示公告|
|onAnnouncementRelease|发布和修改公告|
|onAnnouncementRemove|删除公告|
|onLoginError|登录出现错误时的回调|
|onLiveStarting|移动web端直播中的回调|
|onStartRollCall|开始签到|
|onStartLottery|开始抽奖|
|onWinLottery|中奖|
|onStopLottery|结束抽奖|
|onStartVote|开始答题（voteType:0/1; 0为单选题，1为多选题）|
|onStopVote|结束答题|
|onVoteResult|答题统计|
|window.on_cc_live_accept_interaction|讲师接受互动信息|
|window.on_cc_live_interaction_message|互动信息|
|window.on_cc_live_interaction_chatusers|已经在聊天的列表信息|
|window.on_cc_live_interaction_disconnect|挂断互动信息|
|showUserCount|是否显示在线人数（0为不显示，1为显示）|
|onLiveDesc|显示简介|
|onBroadcastMsg|收到广播消息|
|onQaPublish|发布问题|
|onRoomSetting|直播间布局配置|
|onQuestionnairePublish|发布问卷|
|onQuestionnairePublishStop|结束发布问卷|
|onOnlineTeachers|获取讲师列表|
|window.on_cc_swf_loading_completed|flash播放器加载完成|
|window._onStart|PC端直播中的回调|
|onExternalQuestionnairePublish|第三方问卷调查|

### 5.3 返回值说明

```javascript
onPublicChatMessage:
{
    "userid":"4ccd73b2fb1a4b63be1043b6c4c225dc", // 发送者id
    "username":"name",   // 发送者名字
    "userrole":"student",   // 发送者身份
    "useravatar":"img",   // 发送者头像
    "msg":"rrr",   // 消息内容
    "time":"16:45:08",   // 发送时间
    "usercustommark": ""  // 聊天自定义参数
}

onPrivateChatMessage:
{
    "fromuserid":"7a4715874d504b8db78cb5b77d66b8c8",  // 发送者id
    "fromusername":"name",   // 发送者名字
    "touserid":"33ed40d2d7b746919219789733b5bdd4",  // 接收者id
    "tousername":"第三方士大夫",   // 接收者名字
    "msg":"发反反复复",   // 消息内容
    "time":"17:22:15"   // 发送时间
}

onPrivateAnswer:
{
    "fromuserid":"33ed40d2d7b746919219789733b5bdd4",  // 发送者id
    "fromusername":"第三方士夫",  // 发送者名字
    "fromuserrole":"student",   // 发送者身份
    "touserid":"7a4715874d504b8db78cb5b77d66b8c8",  // 接收者id
    "tousername":"name",   // 接收者名字
    "msg":"阿斯蒂芬",   // 消息内容
    "time":"17:26:24"  // 发送时间
}

onQuestion:
{
    "action":"question",  // 提问
    "time":-1,
    "value":
    {
        "userId":"C783F0F7CB77E1F3",  // 提问者id
        "userName":"name",   // 提问者名字
        "content":"123145",  // 提问内容
        "userAvatar":"img",     // 提问者头像
        "id":"1B5BBA4826FFE337"   // 问题id
    }
}

onAnswer:
{
    "action":"answer",   // 回答
    "time":-1,
    "value":
    {
        "content":"ghghjgug",   // 回答内容
        "isPrivate":0,    // 是否仅提问者可见
        "questionId":"1B5BBA4826FFE337",   // 问题id
        "questionUserId":"C783F0F7CB77E1F3",   // 提问者id
        "userId":"ebadb3d414c3471786d095c93bab8cb5",  // 回答者id
        "userName":"www",   // 回答者名字
        "userAvatar":"img",    // 回答者头像
        "userRole":"publisher"   // 回答者身份
    }
}

userRole和fromuserrole对应关系表示如下:
    unknow: 未知角色;
    publisher: 主讲;
    teacher: 助教;
    host: 主持人;
    student: 学员（观众）;
```

### 5.4 关键代码示例

```javascript
<script type="text/javascript">

$(function(){

    // 开始直播
    DWLive.onLiveStart = function(j){
        console.log(j);
    }

    // 停止直播
    DWLive.onLiveEnd = function(j){
        console.log(j);
    }

    // 在线人数
    DWLive.onUserCountMessage = function(j){
        console.log(j);
    }

   // 开始直播后显示公告
    DWLive.onAnnouncementShow = function (j) {
        console.log(j);
    };

    // 修改公告,发布公告
    DWLive.onAnnouncementRelease = function (j) {
        console.log(j);
    };

    // 删除公告
    DWLive.onAnnouncementRemove = function (j) {
        console.log(j);
    };

    // 接收公聊
    DWLive.onPublicChatMessage = function(j){
        console.log(j);

        DWLive.barrage(j,'0xff0000'); // 发送弹幕
    }

    // 接收私聊
    DWLive.onPrivateChatMessage = function(j){
        console.log(j);
    }

    // 接收私聊回复
    DWLive.onPrivateAnswer = function(j){
        console.log(j);
    }

    // 提问
    DWLive.onQuestion = function(j){
        console.log(j);
    }

    // 接收回答
    DWLive.onAnswer = function(j){
        console.log(j);
    }

    // 直播间布局配置
    DWLive.onRoomSetting = function (data) {
        var t = data.layout_video_main;
        if (t === 'true') {
            Ui.toggleVideo(true);
        } else {
            Ui.toggleVideo(false);
        }
    };

    // 通知
    DWLive.onInformation = function(j){ // 禁言
        console.log(j);
    }

    $(".btnsend").click(function(){
        var msg = $(".chatinput").val();
        DWLive.sendPublicChatMsg(msg); // 发送公聊
    })

    $(".qasend").click(function(){
        var msg = $(".qainput").val();
        DWLive.sendQuestionMsg(msg); // 发送问题
    })
    
    $(".setsound").click(function(){
       DWLive.setSound(0.5);  // 设置音量(0-1)
    })
})

</script>
```

## 6.备注与说明

响应事件返回的默认都为字符串格式，请自行按需求转化为JSON对象。

### 6.1 表情和a链接解析处理方法

```
function showEm(str) {
    if (!$.trim(str)) {
        return '';
    }
    str = str.replace(/\</g, '&lt;');
    str = str.replace(/\>/g, '&gt;');
    str = str.replace(/\n/g, '<br/>');
    str = str.replace(/\[em_([0-9]*)\]/g, '<img src="//view.csslcloud.net/img/em/$1.gif" border="0" />');
    str = str.replace(/\[em2_([0-9]*)\]/g, '<img src="//view.csslcloud.net/img/em2/$1.png" border="0" />');

    var nmsg = '';
    $.each(str.split(' '), function (i, n) {
        n = $.trim(n);
        if (n.indexOf('[uri_') == 0 && n.indexOf(']') == n.length - 1 && n.length > 6) {
            var u = n.substring(5, n.length - 1) + ' ';
            nmsg += '<a target="_blank" style="color: #2f53ff" href="' + u + '">' + u + '</a>' + ' ';
        } else {
            nmsg += n + ' ';
        }
    });

    return nmsg;
}
```

需要发送带链接的a标签时，格式如下：[uri_http://www.xxx.com] （注意：前后都需要加空格）

在收发消息的时候，用showEm('消息内容')处理一下消息内容即可，原理就是匹配[em2_*]，让它变为对应的表情图片，匹配[uri _ *]，让它变为可点击的a链接。

### 6.2 demo使用方法

demo下载地址： [http://dl.csslcloud.net/live/sdk/web/demo_v2.3.0.zip](http://dl.csslcloud.net/live/sdk/web/demo_v2.3.0.zip)
下载后解压，live.html和mobile.html为直播demo，demo中注释的地方是直播SDK核心代码。
```
<!-- 直播视频模块 -->
<div id="livePlayer"></div>

<!-- 直播文档模块 -->
<div id="drawPanel"></div>


    // 直播SDK参数配置
    DWLive.init({
        userid: 'DBF655332633F3BC',
        roomid: 'EA6FFC84A47EF8169C33DC5901307461',
        viewername: 'websdk',
        language: 'en'
    });
```

## 7.Q&A
### 7.1 网络库兼容的问题

Web SDK及其依赖库均为网络依赖库，无需下载和安装。端口均使用默认端口443和80，如果用户线上引入了Web SDK端口非80或443，会导致Web SDK无法正确获取依赖库而产生错误。

### 7.2 连麦互动问题

视频连麦功能目前支持谷歌浏览器，https协议。连麦时请检软件谷歌浏览器权限和硬件摄像头和麦克风是否能够正常使用。