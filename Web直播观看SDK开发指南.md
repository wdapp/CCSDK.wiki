[TOC]
## 1.概述
Web Live SDK 是适用于Web平台的云直播SDK，使用此SDK可以与CC视频云服务进行对接，在Web端使用CC视频的直播观看功能。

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
* 具备基本的Web前端开发能力
* 准备接入CC视频的直播SDK观看功能
* 对CC云直播产品使用方法有基础的了解，[使用帮助地址](http://doc.bokecc.com/live/manual/introduction/)。

## 2.开发准备

### 2.1 开发环境
* WebStorm: Web 开发IDE
* google浏览器 : 运行环境

### 2.2 依赖库
直播SDK依赖于jQuery，请自行引入 jQuery 库，版本没有要求。

## 3.快速集成

引用 Web SDK 依赖库及其文件均为网络库，无需下载和安装。

### 3.1 页面引入 jQuery

```
<script src="//view.csslcloud.net/js/jquery-1.9.0.min.js" type="text/javascript"></script>
```

### 3.2 页面引入 JS SDK

```
<script src="//view.csslcloud.net/js/liveSDK.js" type="text/javascript"></script>
```

### 3.3 视频模块

在Web直播页面添加如下代码，添加视频模块，SDK会自动向标签中添加并配置视频播放器（h5页面自动加载video标签、pc页面自动加载flash）：

```HTML
<div id="livePlayer"></div>
```
### 3.4 文档模块

在Web直播页面添加如下代码，添加文档模块，SDK会自动向标签中添加并配置image：

```HTML
<div id="drawPanel"></div>
```

### 3.5 初始化

在直播界面进行初始化sdk：

```javascript
<script type="text/javascript">
    DWLive.init({
        userid: 'userid',
        roomid: 'roomid',
        viewername: 'name',
        viewertoken: 'token',
        viewercustomua: 'android',
        language: 'en'
    });
</script>
```

参数说明：

|       参数     |       说明      |
| :------------- | :-------------  |
| userid	 | 用户 id，不可为空 |
| roomid         | 直播间id，不可为空 |
| viewername	 | 用户名称，可为空 |
| viewertoken	 | 需要密码验证方式时，不可为空 |
| viewercustomua | 自定义UA参数，配合接口验证使用，可为空 |
| language	 | en，英文版flash播放器，可为空 |

### 3.6 快速集成说明
完成上面的步骤后，基本上我们就能够观看到直播间的视频画面和文档画面了，也就基本完成了CC直播的核心功能的集成，即观看视频和观看文档的功能。后续在第4节会对CC直播SDK提供的其他的功能特性的使用做详细的说明。

## 4.功能使用

功能使用时相关的核心类：DWLive（直播核心对象），windows（直播回调接口对象）。

### 4.1 聊天功能

聊天功能分为公共聊天和私聊，聊天时主动调用的方法在DWLive对象上，相关方法如下：

|       API     |       说明      |
| :------------- | :-------------  |
| sendPublicChatMsg(msg)	 | 发送公聊，msg:消息内容 |
| sendPrivateChatMsg(touserid,tousername,msg) | 	发送私聊， touserid:接收者的viewerid，tousername:接收者的viewername，msg:消息内容 |

聊天功能的核心回调对象DWLive，相关的回调方法如下：

|       API     |       说明      |
| :------------- | :-------------  |
| onPublicChatMessage |	收到公聊和自己发送的公聊 |
| onPrivateChatMessage | 收到自己发送的私聊，如果用户被禁言可以通过此方法接收自己发送的聊天信息 |
| onPrivateAnswer |收到私聊回复|
| onInformation | 收到群体禁言通知 |

### 4.2 问答功能

提问时主动调用的方法在DWLive对象中，相关方法如下：

|       API     |       说明      |
| :------------- | :-------------  |
| sendQuestionMsg(msg)|	发送问题，msg:消息内容|

问答功能的核心回调对象DWLive，相关的回调方法如下：

|       API     |       说明      |
| :------------- | :-------------  |
|onQuestion|	自己发送的问题和别人发送的问题都会从此接口回调回来。|
|onAnswer|	收到回答|
|onQaPublish|	客户端发布问题回掉事件|

### 4.3 签到功能
签到时主动调用的方法在DWLive对象中，相关方法如下：

|       API     |       说明      |
| :------------- | :-------------  |
|answerRollcall(rid, pid)|签到，rid:rollcallId，pid:publisherId|

签到功能的核心回调对象为DWLive，相关的回调方法如下：

|       API     |       说明      |
| :------------- | :-------------  |
|onStartRollCall|	开始签到|

### 4.4 抽奖功能
此功能为方法回调功能，相关对象DWLive，相关方法如下：

|       API     |       说明      |
| :------------- | :-------------  |
|onStartLottery	|开始抽奖|
|onWinLottery	|中奖|
|onStopLottery	|结束抽奖|

### 4.5 公告功能
此功能为方法回调功能，相关对象DWLive，相关方法如下：

|       API     |       说明      |
| :------------- | :-------------  |
|onAnnouncementShow	|开始直播后显示公告|
|onAnnouncementRelease	|发布和修改公告|
|onAnnouncementRemove	|删除公告|

### 4.6 问卷功能

问卷功能主动调用的方法在DWLive对象中，相关方法如下：

|       API     |       说明      |
| :------------- | :-------------  |
|getPublishingQuestionnaire|	直播中获取问卷|

问卷功能的核心回调对象为DWLive，相关的回调方法如下：

|       API     |       说明      |
| :------------- | :-------------  |
|onQuestionnairePublish| 发布问卷|
|onQuestionnairePublishStop|	结束发布问卷|
|onExternalQuestionnairePublish|	第三方问卷调查|

### 4.7 广播功能

此功能为方法回调功能，相关对象DWLive，相关方法如下：

|       API     |       说明      |
| :------------- | :-------------  |
|onBroadcastMsg|	收到广播消息|

### 4.8 答题卡功能（投票功能）

答题卡功能主动调用的方法在DWLive对象中，相关方法如下：

|       API     |       说明      |
| :------------- | :-------------  |
|replyVote(voteid, option, pid) |	答题，voteid:voteId，option:答题选项，pid:publisherId|

答题卡功能的核心回调对象为DWLive，相关的回调方法如下：

|       API     |       说明      |
| :------------- | :-------------  |
|onStartVote|	开始答题（voteType:0/1; 0为单选题，1为多选题）|
|onStopVote|	结束答题|
|onVoteResult|	答题统计|

### 4.9 连麦功能
连麦功能主动调用的方法在DWLive对象中，相关方法如下：

|       API     |       说明      |
| :------------- | :-------------  |
|requestInteraction	|请求语音互动|
|hangupInteraction	|挂断双向视频|
|enterInteractionRoom	|进入互动房间|
|sendInteractionMessage	|发送互动信息|

连麦功能的核心回调对象为window，相关的回调方法如下：

|       API     |       说明      |
| :------------- | :-------------  |
|window.on_cc_live_accept_interaction	|讲师接受互动信息|
|window.on_cc_live_interaction_message	|互动信息|
|window.on_cc_live_interaction_chatusers|	已经在聊天的列表信息|
|window.on_cc_live_interaction_disconnect|	挂断互动信息|

### 4.10 音频模式
此功能为主动调用功能，调用的方法在DWLive对象中，相关方法如下：

|       API     |       说明      |
| :------------- | :-------------  |
|onlyAudio()	|只听音频|

### 4.11 获取在线人数
此功能为方法回调功能，相关对象DWLive，相关方法如下：

|       API     |       说明      |
| :------------- | :-------------  |
|onUserCountMessage|	在线人数|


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

### 7.3 浏览器兼容问题

SDK不支持IE8及以下版本浏览器。使用IE8以上版本浏览器，Google、火狐、Opera、Safari等主流浏览器建议使用最新版本。




