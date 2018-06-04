[TOC]

## 1.概述
Web SDK 是适用于Web平台的云直播SDK，使用此SDK可以与CC视频云直播服务进行对接，在Web端使用CC视频的直播回放功能。

### 1.1 功能特性
|            功能                            | 描述      |
| :--------------------------------------- | :------- |
| 视频	 | 支持回放直播视频	 |
| 文档 | 支持回放文档及ppt动画展示    |
|聊天| 支持聊天回放|
| 问答	 | 支持问答回放|

### 1.2 阅读对象
本文档为技术文档，需要阅读者：
* 具备基本的Web前端开发能力
* 准备接入CC视频的直播SDK回放功能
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
<script src="//view.csslcloud.net/js/playbackSDK.js" type="text/javascript"></script>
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
    $.DW.config({
       userId: 'userId',
       roomId: 'roomId',
       recordId: 'recordId',
       viewername: 'name',
       viewertoken: 'password'
   });
</script>
```

参数说明：

|       参数     |       说明      |
| :------------- | :-------------  |
|userId|用户id，不可为空|
|roomId|直播间id，不可为空|
|recordId|回放id，不可为空|
|viewername|观看者名字，可为空，接口验证时必填|
|viewertoken|观看密码，可为空，接口验证时必填|

### 3.6 快速集成说明
完成上面的步骤后，基本上我们就能够观看到直播回放的视频画面和文档画面了，也就基本完成了CC直播回放的核心功能的集成，即观看回放视频和观看回放文档的功能。后续在第4节会对CC直播SDK提供的其他的功能特性的使用做相关说明。

## 4.功能使用

功能使用时相关的核心类：DWLive（直播核心对象），windows（直播回调接口对象）。

### 4.1 回放响应事件 API

|       参数     |       说明      |
| :------------- | :-------------  |
|on_cc_live_chat_msg|显示全部聊天信息|
|on_cc_live_chat_msg_sync|同步显示聊天信息|
|on_cc_live_qa_question|显示提问信息|
|on_cc_live_qa_answer|显示回答信息|
|on_cc_callback_pages|返回文档信息对象|
|on_cc_login_error|登录失败回调|
|on_cc_live_player_load|播放器加载完成，仅支持pc端|
|on_player_start|播放开始，仅支持pc端|
|on_spark_player_pause|播放暂停，仅支持pc端|
|on_spark_player_resume|恢复播放，仅支持pc端|
|on_spark_player_end|播放停止，仅支持pc端|

返回值说明

```javascript
on_cc_live_chat_msg:
{
    "//": "发送聊天信息的用户ID",
    "userid": "7f3a0c7c496a4a2b86d8e51e358193fd",
    "//": "发送聊天信息的用户名称",
    "username": "老张",
    "//": "发送时间",
    "time": 20,
    "//": "聊天内容",
    "msg": "Hello World.",
    "//": "发送者头像",
    "useravatar": "http://www.bokecc.com/static/cms/image/cc-video/navlogo-big.png",
    "//": "发送者角色，student：学生，teacher：助教，publisher：讲师",
    "userRole": "student",
    "//": "用户自定义参数",
    "usercustommark": ""
}

on_cc_live_qa_question:
{
    "action": "question",
    "value": {
        "//": "问题ID",
        "id": "49CE0XF718D5AA52",
        "//": "问题内容",
        "content": "我从哪里来？",
        "//": "提问者ID",
        "userId": "92aa0c1965d842ec9b443270f5734124",
        "//": "提问者名称",
        "userName": "T",
        "//": "提问者头像",
        "userAvatar": "http://www.bokecc.com/static/cms/image/cc-video/navlogo-big.png",
        "//": "该问题是否已发布，1：已发布，0：未发布",
        "isPublish": 1
    }
}

on_cc_live_qa_answer:
{
    "action": "answer",
    "value": {
        "//": "问题ID",
        "questionId": "49CE0XF718D5AA52",
        "//": "回答内容",
        "content": "石头里",
        "//": "是否是私密回答，1：私密回答，0：公共回答",
        "isPrivate": 1,
        "//": "回答者用户ID",
        "userId": "71120e4cc905425f8da91945c7df2df6",
        "//": "回答者名称",
        "userName": "孙悟空",
        "//": "回答者头像"
        "userAvatar": "",
        "//": "回答者角色",
        "userRole": "回答者角色，teacher：助教，publisher：讲师"
    }
}

on_cc_callback_pages:
{
    "time": 11,   // 图片时间
    "url": "http://image.csslcloud.net/image/3CD4C4DF4DF8E0CB9C33DC5901307461/73D088D5AC02E6B1/0.jpg",  // 图片地址
    "docId": "73D088D5AC02E6B1",  // 文档id
    "docName": "英语.pptx",  // 文档名称
    "docTotalPage": 11,  // 文档总页数
    "pageNum": 0,  // 当前页码
    "encryptDocId": "73D088D5AC02E6B1",  // 加密id
    "useSDK": false
}

userRole和answerUserRole对应关系表示如下:
    unknow: 未知角色;
    publisher: 主讲;
    teacher: 助教;
    host: 主持人;
    student: 学员（观众）;

```

跳转到指定时间播放

```javascript
<script type="text/javascript">
     $.DW.seek(time);   // 跳转到指定时间播放，time单位为秒
</script>
```

获取当前播放时间

```javascript
<script type="text/javascript">
     $.DW.getPlayerTime();   // 获取当前播放时间
</script>
```

获取视频总时长

```javascript
<script type="text/javascript">
     window.on_cc_live_player_load = function () { // 播放器加载完毕
          console.log($.DW.getDuration()); // 获取视频总时长
     };
</script>
```

文档自适应

```javascript
$.DW.docAdapt(true); // true为打开自适应，false为关闭，默认为关闭，仅支持PC端
```

### 4.2 回放flash播放器API

|       参数     |       说明      |
| :------------- | :-------------  |
|$.DW.isShowBar(0)|隐藏视频播放控制条，0为打开，1为隐藏，默认为打开|
|$.DW.getBuffer()|获取buffer|
|$.DW.setVolume()|设置音量，0-1|
|$.DW.getVolume()|获取音量|
|$.DW.play()|播放暂停|
|$.DW.setZScale()|缩放视频画面，number（0-1）|
|$.DW.getZScale()|获取视频画面缩放比例|
|$.DW.setScale()|设置视频窗口比例（"full", "scale43", "scale169", "original"）|
|$.DW.getScale()|获取视频窗口比例|
|$.DW.openSettingPanel()|打开设置面板|

### 4.3 demo使用方法

demo下载地址： [ http://dl.csslcloud.net/live/sdk/web/demo_v2.3.0.zip]( http://dl.csslcloud.net/live/sdk/web/demo_v2.3.0.zip)

下载后解压，playback.html和playback-mobile.html为回放demo，demo中注释的地方是回放SDK核心代码。

```javascript
<!-- 回放视频模块 -->
<div id="playbackPlayer"></div>

<!-- 回放文档模块 -->
<div id="playbackPanel"></div>


// 回放SDK参数配置
$.DW.config({
    userId: '746FA73A9959FD6F',
    roomId: 'AEC7C19E901650059C33DC5901307461',
    recordId: 'E4FA3BF3D7004936',
    viewername: 'name',
    viewertoken: '111'
});
```

## 5.API查询

[http://doc.bokecc.com/live/dev/websdk/](http://doc.bokecc.com/live/dev/websdk/)

## 6.Q&A

### 6.1 浏览器兼容问题
SDK不支持IE8及以下版本浏览器。使用IE8以上版本浏览器，Google、火狐、Opera、Safari等主流浏览器建议使用最新版本。
