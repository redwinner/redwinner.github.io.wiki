
## Demo参数列表详解

https://redwinner.github.io/brtc/brtc.html?roomname=8888&userid=123456789



# |请求参数名      | 缩写 | 含义 | 默认值|
  | :-----| :---- | :---- |。
* |roomname      | r | 房间名 | '8888'|
* |appid         | a | AppID 值 | ''|
* |userid        | u | 用户ID号 | 随机值|
* |displayname   | d | 用户显示名称 | 
* |token         | t | token串 | 对于开启了CA的appid 需要token|
* |listener_only | l | 是否只是听众 | 不是听众|
* |sharescreen   | ss| 是否屏幕分享 | 
* |brtcserver    | s | BRTC服务器地址 | 
* |rtmpserver    | - | RTMP转推服务器地址 | ''
* |rtmpmix       | - | RTMP转推是否混流 | true
* |rtmpmixtemplate | - | RTMP转推混流模版 | 无
* |rtmpmixlayoutindex | - | RTMP转推混流模版布局位置 | 无
* |audiocodec    | ac | 音频编码名称 | opus
* |videocodec    | vc | 视频编码名称 | h264
* |no_autosubscribe | ns | 不自动拉流 | 
* |no_autopublish | np | 不自动推流 | 
* |no_video      | nv | 推流不使用视频 |
* |no_audio      | na | 推流不使用音频 |
* |no_receivingvideo | - | 不接收视频 |
* |no_receivingaudio | - | 不接收音频 |
* |no_showvideobps | - | 不显示码率 |
* |videoprofile  | vp | 视频配置 |  
* |screenprofile | -  | 屏幕共享视频配置 |  
* |candidateip   | c  | 指定候选地址IP |  用于专网NAT转发
* |candidateport | cp | 指定候选地址端口号 |  用于专网NAT转发
* |mediaserverip | mi | 指定媒体服务器IP |  
* |mediaserverdn | mn | 指定媒体服务器DNS |  
* |no_showspinner | - | 不显示视频加载进度 |  
* |bitrate        | b | 设置视频码率 |  
* |audiobitrate   | - | 设置音频码率 |  
* |textroom       | - | 文本聊天模式 |  
* |no_mirrorlocalvideo | - | 不镜像本地视频 |  
* |reportmonitordata | - | 上报监控数据 |  
* |dynamicvideoview | - | 动态创建videoview |  
* |log            | - | 打开log |  
* |test           | - | 打开测试开关, 会加载vConsole, 用于手机调试等环境 |  

