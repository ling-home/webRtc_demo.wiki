[TOC]



# 0. 房间级监听事件

## 0.1 登录监听

登录监听主要是对初始化sdk的参数进行验，并与服务端建立连接
事件监听，建议在初始化sdk后做监听

### 0.1.1 登录成功

join登录成功以后，给客户返回配置信息data

返回 data 部分数据格式如下

```javascript
{

     result:"OK",
     data:{
    
            "desc": "9DC1A878A164F696",   //房间描述
    
            "talker_bitrate": 200,      //学生推流码率
    
            "publisher_bitrate": 200,    //老师推流码率
    
           "live": {
          		"id": 1231,   // 直播id
              	"status": 0,   // 1为开始
              	"last": "2000" // 如果status为1，则last为直播持续时长，单位毫秒
    			"startTime":"1503908480000"  //直播开始时间戳
            }
    
            "max_streams": 6,   //允许最大视频流数
    
            "name": "ha",      //用户昵称
    
            "result": "OK",
    
            "user": {
    
    	         "id": "6e373a456cd04b45b00f7b97986a45fc",   //用户唯一id
    
    	         "name": "123123123",   //用户name
    
    	         "role": "talker",    //'talker'学生   'presenter'老师
    
    	         "roomid": "EC05E15A770D84AC9C33DC5901307461", // 房间id
    
            },
    
            "video_mode": 1,   // 视频模式1为音视频模式  ， 2为仅音频模式
    
            "is_follow": '',  // 默认为空，如果是跟随模式，则为流id
    
            "max_users": 1, // 最大支持连麦人数
    
            "allow_chat": true  // 是否允许发言，默认为True, 房间级配置
    
            "allow_audio": true   // 是否允许麦克风 默认为True, 房间级配置
    
            "allow_speak": true  // 是否允许上麦，默认为True 房间级配置
    
            "rtspurl": "" //第三方推流地址
    	}
    }

```

### 0.1.2 登录失败

初始化sdk验证失败

## 0.2  加入流房间监听

加入流房间是准备视频流环境，满足用户推拉流需要

### 0.2.1 加入房间成功

加入房间成功，标志着视频流服务已准备完成

### 0.2.2 加入房间失败

加入房间失败，视频流服务准备出错

### 0.3 socke.io监听事件
监听pusher的监听事件
### 0.3.1 画板组件监听
监听画板pusher事件
```javascript
 mSocket.on(“page_change”, mPageChangeListener);
 mSocket.on(“animation_change”,mPPtAnimationListener);
 mSocket.on(“draw”, mDrawListener);
```
获取到pusher数据以后，通知画板组件处理
```javascript
/**
     * 画板和文档接口
     */
    public interface OnDocViewListener {
        /**
         * 画板和普通ppt以及图片展示
         */
        void onImageView(String json);
        /**
         * ppt动画展示
         */
        void onWebView(String json);
        /**
         * 画笔数据
         */
        void onDrawData(String json);
    }
```
### 0.3.2 聊天组件监听
监听聊天pusher事件
```javascript
   mSocket.on("chat_message", mChatMessageListener);
   mSocket.on("media_chat", mChatImageListener);
```
获取到pusher数据以后，通知聊天组件处理
```javascript
 /**
     * 聊天组件化监听器
     */
    public interface onChatListener{

        /**
         * 聊天信息通知
         * @param message
         */
        void onChatMessage(String message);

        /**
         * 发送图片通知
         */
        void onChatImage(String image);

        /**
         * 禁言单个通知
         *监听switch_user_settings pusher事件
         * @param userid      当前被老师操作的用户id
         * @param isAllowChat <ul><li>true解除禁言</li><li>false禁言</li></ul>
         */
        void onGagOne(String userid, boolean isAllowChat);

        /**
         * 禁言全体通知
         *监听room_context pusher事件
         * @param isAllowChat <ul><li>true老师解除全体禁言</li><li>false老师开启全体禁言</li></ul>
         */
        void onGag(boolean isAllowChat);
    }
```
### 0.3.3 排麦组件监听
监听排麦pusher事件
```javascript
 mSocket.on("room_context", mRoomContextListener);
 mSocket.on( "kick_out", mKickOutListener);
 mSocket.on("speak_context", mQueueMaiListener);
```
获取到pusher数据以后，通知排麦组件处理麦序逻辑
```javascript
/**
     * 排麦组件监听事件
     */
    public interface OnBarLeyListener {
        /**
         * roomContext事件
         * @param roomContext
         */
        void onRoomContext(String roomContext);

        /**
         * speaker_context事件
         * @param queueMai
         */
        void onQueueMai(String queueMai);

        /**
         * 监听switch_settings pusher事件的classtype字段
         * 连麦模式更新通知
         *
         * @param mode {@link #LIANMAI_MODE_NAMED},{@link #LIANMAI_MODE_FREE}
         */
        void onUpdate(@LianmaiMode int mode);

        /**
         * 举手通知
         *
         * @param userid   举手的用户
         * @param isHandup <ul><li>true举手</li><li>false取消举手</li></ul>
         */
        void onHandup(String userid, boolean isHandup);
    }
```
# 1. 流相关方法

## 1.1 本地流相关方法

### 1.1.1 创建本地流
创建本地流，需要
```javascript
 public CCStream createLocalStream(@NonNull LocalStreamConfig config) throws StreamException {
```

参数说明：

| 参数名称   | 参数类型 | 说明                         | 是否必须 |
| ---------- | -------- | ---------------------------- | -------- |
| config    | LocalStreamConfig | 创建本地流自定义参数         | 必选     |

### 1.1.2 关闭远程流声音

```javascript
public void pauseAudio(@NonNull CCStream stream, final CCAtlasCallBack<Void> callBack) {
```

参数说明：

| 参数名称   | 参数类型 | 说明       | 是否必须 |
| ---------- | -------- | ---------- | -------- |
| stream   | CCStream | 远程流 | 必选     |
| success    | function | 成功回调   | 可选     |
| fail       | function | 失败回调   | 可选     |


### 1.1.3 开启远程流声音

```javascript
  public void playAudio(@NonNull CCStream stream, final CCAtlasCallBack<Void> callBack) {
```

参数说明：

| 参数名称   | 参数类型 | 说明       | 是否必须 |
| ---------- | -------- | ---------- | -------- |
| stream     | CCStream | 本地流名称 | 必选     |
| success    | function | 成功回调   | 可选     |
| fail       | function | 失败回调   | 可选     |

### 1.1.4 关闭本地流视频画面

```javascript
 public void pauseVideo(@NonNull CCStream stream, final CCAtlasCallBack<Void> callBack) {
```

参数说明：

| 参数名称   | 参数类型 | 说明       | 是否必须 |
| ---------- | -------- | ---------- | -------- |
| stream     | CCStream | 本地流名称 | 必选     |
| success    | function | 成功回调   | 可选     |
| fail       | function | 失败回调   | 可选     |

### 1.1.5 开启本地流视频画面

```javascript
public void playVideo(@NonNull CCStream stream, final CCAtlasCallBack<Void> callBack) {
```

参数说明：

| 参数名称   | 参数类型 | 说明       | 是否必须 |
| ---------- | -------- | ---------- | -------- |
| stream     | CCStream | 本地流名称 | 必选     |
| success    | function | 成功回调   | 可选     |
| fail       | function | 失败回调   | 可选     |


### 1.1.6 销毁本地流的资源

```javascript
public void destoryLocalStream() {
```

### 1.1.7  推送本地流

```javascript
  public synchronized void publish(final CCAtlasCallBack<Void> callBack) {
```

参数说明：

| 参数名称   | 参数类型 | 说明               | 是否必须 |
| ---------- | -------- | ------------------ | -------- |
| success    | function | 成功回调（含参数） | 可选     |
| fail       | function | 失败回调（含参数） | 可选     |


### 1.1.8  取消推送本地流

```javascript
 private synchronized void _publish(final CCAtlasCallBack<Void> callBack) {
```

参数说明：

| 参数名称   | 参数类型 | 说明               | 是否必须 |
| ---------- | -------- | ------------------ | -------- |
| success    | function | 成功回调（含参数） | 可选     |
| fail       | function | 失败回调（含参数） | 可选     |

## 1.2 远程流方法

### 1.2.1 订阅远程流

```javascript
public synchronized void SubscribeStream(CCStream remoteStream, CCAtlasCallBack<CCStream> callBack)
            throws StreamException {
```

参数说明：

| 参数名称  | 参数类型 | 说明                                 | 是否必须 |
| --------- | -------- | ------------------------------------ | -------- |
| remoteStream | CCStream | 要订阅的流对象                    | 必选     |
| success   | CCStream | 成功回调（含参数）                   | 可选     |
| fail      | function | 失败回调（含参数）                   | 可选     |

### 1.2.2 取消订阅远程流

```javascript
 public synchronized void unSubscribeStream(CCStream remoteStream, CCAtlasCallBack<Void>
            callBack) throws StreamException {
```

参数说明：

| 参数名称    | 参数类型 | 说明               | 是否必须 |
| ----------- | -------- | ------------------ | -------- |
| unSubStream | object   | 要取消订阅的流对象 | 必选     |
| success     | function | 成功回调（含参数） | 可选     |
| fail        | function | 失败回调（含参数） | 可选     |


## 1.3 监听流相关事件

事件监听，建议在初始化sdk后做监听

### 1.3.1 监听有流可订阅事件

监听atlas的流服务事件，如果是使用了排麦组件，通过OnBarLeyClientObserver监听器通知排麦组件，如果不是则通过OnNotifyStreamListener监听器通知用户订阅

```javascript
@Override
public void onStreamAdded(RemoteStream remoteStream) {
```

### 1.3.2 监听通知移除流事件

房间内有流移除会收到此通知

```javascript
    @Override
    public void onStreamRemoved(RemoteStream remoteStream) {
});
```

## 1.4  部分高级功能

### 1.4.1 推流至cdn平台

直播开启后，讲师端推流成功后，可以调用该方法，将房间内的流推入cdn平台

```javascript
 public void addExternalOutput(@NonNull String serverUrl, final CCAtlasCallBack<Void> callBack) {
```

参数说明：

| 参数名称 | 参数类型 | 说明               | 是否必须 |
| -------- | -------- | ------------------ | -------- |
| url      | String   | 推流地址           | 可选     |
| success  | function | 成功回调（含参数） | 可选     |
| fail     | function | 失败回调（含参数） | 可选     |


### 1.4.2 取消推流至cdn平台

讲师端调用推流至cdn平台成功后，如果要取消推送，可以调用该方法

```javascript
 public void removeExternalOutput(@NonNull String serverUrl, final CCAtlasCallBack<Void> callBack) {
```

参数说明：

| 参数名称 | 参数类型 | 说明               | 是否必须 |
| -------- | -------- | ------------------ | -------- |
| url      | String   | 推流地址           | 可选     |
| success  | function | 成功回调（含参数） | 可选     |
| fail     | function | 失败回调（含参数） | 可选     |


### 1.4.3 更新推流平台地址

```javascript
 public void updateExternalOutput(@NonNull String serverUrl, final CCAtlasCallBack<Void> callBack) {
```

参数说明：

| 参数名称 | 参数类型 | 说明               | 是否必须 |
| -------- | -------- | ------------------ | -------- |
| url      | String   | 推流地址           | 必选     |
| success  | function | 成功回调（含参数） | 可选     |
| fail     | function | 失败回调（含参数） | 可选     |


### 1.4.4 mix 流

此方法只有讲师角色有权限调用，将本地流合并入混流

```javascript
public void mix(final CCAtlasCallBack<Void> callBack) {
```

参数说明：

| 参数名称 | 参数类型 | 说明               | 是否必须 |
| -------- | -------- | ------------------ | -------- |
| success  | function | 成功回调（含参数） | 可选     |
| fail     | function | 失败回调（含参数） | 可选     |

### 1.4.5 unMix 流

此方法只有讲师角色有权限调用，将已加入混流的流取消混流

```javascript
public void unmix(final CCAtlasCallBack<Void> callBack) {
```

参数说明：

| 参数名称 | 参数类型 | 说明               | 是否必须 |
| -------- | -------- | ------------------ | -------- |
| success  | function | 成功回调（含参数） | 可选     |
| fail     | function | 失败回调（含参数） | 可选     |

### 1.4.6 设置混流位置

此方法只有讲师角色有权限调用，为已加入混流的流设置显示区域

```javascript
public void setRegion(@NonNull CCStream stream, final CCAtlasCallBack<Void> callBack) {
```

参数说明：

| 参数名称  | 参数类型 | 说明               | 是否必须 |
| --------- | -------- | ------------------ | -------- |
| stream | stream | 设置混流参数       | 必选     |
| success   | function | 成功回调（含参数） | 可选     |
| fail      | function | 失败回调（含参数） | 可选     |


### 1.4.7 获取混流位置

此方法只有讲师角色有权限调用，获取已加入混流的流的显示区域

```javascript
 public void getRegion(@NonNull CCStream stream, final CCAtlasCallBack<String> callBack) {
```

参数说明：

| 参数名称  | 参数类型 | 说明               | 是否必须 |
| --------- | -------- | ------------------ | -------- |
| stream    | stream   | 获取混流位置参数   | 必选     |
| success   | function | 成功回调（含参数） | 可选     |
| fail      | function | 失败回调（含参数） | 可选     |

### 1.4.8 获取单条流状态

此方法用于获取已经订阅到或已经推出去的流对象的音视频状态

```javascript
 public void getConnectionStats(@NonNull CCStream stream, final CCAtlasCallBack<ConnectionStatsWrapper> callBack) {
```

参数说明：

| 参数名称 | 参数类型 | 说明                           | 是否必须 |
| -------- | -------- | ------------------------------ | -------- |
| stream   | stream   | 已经订阅到或已经推出去的流对象 | 必选     |
| success  | function | 成功回调（含参数）             | 可选     |
| fail     | function | 失败回调（含参数）             | 可选     |

# 2. 直播间操作api

## 2.1 主动调用事件

### 2.1.1  开启直播

直播开启接口由老师角色去控制

```javascript
 public void startLive(final CCAtlasCallBack<Void> callBack) {
```

参数说明：

| 参数名称 | 参数类型 | 说明               | 是否必须 |
| -------- | -------- | ------------------ | -------- |
| success  | function | 成功回调（含参数） | 可选     |
| fail     | function | 失败回调（含参数） | 可选     |


### 2.1.2 关闭直播

直播关闭接口由老师角色去控制

```javascript
public void stopLive(final CCAtlasCallBack<Void> callBack)
```

参数说明：

| 参数名称 | 参数类型 | 说明               | 是否必须 |
| -------- | -------- | ------------------ | -------- |
| success  | function | 成功回调           | 可选     |
| fail     | function | 失败回调（含参数） | 可选     |


### 2.1.3 判断直播是否开启
老师端是否开启了直播，返回true开始直播，false结束直播
```javascript
 public boolean isRoomLive() {
        return mLiveStatus == 1;
    }
```

##2.2 被动监听事件
事件监听，建议在初始化sdk后做监听

### 2.2.1 监听通知开启直播事件

当老师角色调用开启直播接口后，房间内所有人都会监听到该事件

```javascript
 mSocket.on(“publish_stream”, mStartLiveListener);
```

### 2.2.2 监听通知结束直播事件

当老师角色调用关闭直播接口后，房间内所有人都会监听到该事件

```javascript
 mSocket.on(“end_stream”, mStopLiveListener);
```

### 2.2.3 监听通人员列表变更事件

当有人员上下麦或人员进出房间时会收到该事件

```javascript
onLineUsers = ParseUtil.parseOnLineUsers(queue, mRoomContext.getOnLineUsers());
```