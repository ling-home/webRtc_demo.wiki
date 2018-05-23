[TOC] 
## 1.概述
提供云课堂基础功能，包括推流，拉流，聊天等。为用户提供快速，简便的方法开展自己的实时互动课堂。

### 1.1 功能特性

| |  |  |
| --- | --- | --- |
| 功能特性 | 描述 | 备注 |
| 推拉流 | 支持多人音视频互动 |  |
| 文档 | 支持文档的展示 |  |
| 白板画笔| 支持展示白板及画笔操作 |  |
| 聊天 | 支持图片、文字形式聊天 |  |
| 前后摄像头切换 | 支持手机前后摄像头切换 |  |
| 横竖屏 | 支持手机横屏或竖屏模式布局 |  |
| 点名 | 支持点名功能 |  |
| 答题卡 | 支持答题卡功能 |  |
| 计时器 | 支持计时器功能 |  |
| 布局切换 | 支持实时同步切换课堂布局 |  |
| 连麦模式 | 支持举手、自由、自动三种连麦模式 |  |
| 码率设置 | 支持码率变更 |  |
| 后台播放 | 支持直播退到后台只播放音频 |  |
| 支持https协议 | 支持接口https请求 |  |

### 1.2 阅读对象
本文档为技术文档，需要阅读者：
* 具备基本的Android开发能力
* 准备接入CC视频的猎豹SDK相关功能
* CC基础版本SDK，为了使用硬件媒体编解码器，建议API级别19以上。

## 2.开发准备

### 2.1 开发环境
* Android Studio : Android 开发IDE
* Android SDK : Android 官方SDK

### 2.2 混淆配置
ccclassroom-base.jar已经混淆过，如果需要对应用进行混淆，需要在混淆的配置文件增加如下代码，以防止SDK的二次混淆：
```
-keep public class com.bokecc.sdk.mobile.**{*;}
-keep public class tv.**{*;}
-keep public interface com.bokecc.sdk.mobile.**{*;}
-keep public class org.webrtc.**{*;}
```

## 3.快速集成

注：快速集成主要提供的是观看视频和观看文档的功能(核心功能)。

首先，需要下载最新版本的SDK，下载地址为：

### 3.1 导入jar
|            名称                            | 描述      |
| :--------------------------------------- | :------- | 
| ccclassroom-base.jar	 | CC猎豹核心jar包	 | 

### 3.2 导入so
|            名称                            | 描述      |
| :--------------------------------------- | :------- | 
|libjingle_peerconnection.so|CC连麦依赖native库|

### 3.3 配置依赖库

修改 build.gradle，打开您的工程目录下的 build.gradle，确保已经添加了如下依赖：
```gradle
compile('io.socket:socket.io-client:0.8.3') {
        exclude group: 'org.json', module: 'json'
    }
compile 'com.squareup.okhttp3:okhttp:3.8.1'
compile files('libs/ccclassroom-base.jar')
```
### 3.4 创建SDK实例和视频数据输入代理

创建SDK实例：

```java
 mAtlasClient = new CCAtlasClient(this, Config.PUBLIC_KEY);
 mAtlasClient.addAtlasObserver(mClientObserver);
```
系统代理回调：

```java
  private CCAtlasClient.AtlasClientObserver mClientObserver = new CCAtlasClient.AtlasClientObserver() {
        @Override
        public void onServerDisconnected() {
            android.os.Process.killProcess(android.os.Process.myPid());
        }

        @Override
        public void onStreamAdded(CCStream stream) {
            if (stream.isRemoteIsLocal()) { // 不订阅自己的本地流
                return;
            }
            Log.e(TAG, "onStreamAdded: [ " + stream.getStreamId() + " ]");
            if (stream.getStreamType() == CCStream.REMOTE_MIX) {
                // 订阅
                mStream = stream;
            }
        }

        @Override
        public void onStreamRemoved(CCStream stream) {
            Log.e(TAG, "onStreamRemoved: [ " + stream.getStreamId() + " ]");
            if (stream.getStreamType() == CCStream.REMOTE_MIX) {
                mStream = null;
                mAtlasClient.unsubcribe(stream, null);
            }
        }

        @Override
        public void onStreamError(String streamid, String errorMsg) {

        }
    };
```

创建本地流：

```java
  private void createLocalStream() {
        LocalStreamConfig config = new LocalStreamConfig.LocalStreamConfigBuilder().build();
        isFront = config.cameraType == LocalStreamConfig.CAMERA_FRONT;
        try {
            mLocalStream = mAtlasClient.createLocalStream(config);
        } catch (StreamException e) {
            showToast(e.getMessage());
        }
    }
```

### 3.5 加入直播间

```java
mAtlasClient.join(sessionid, userAccount, new CCAtlasCallBack<CCBaseBean>() {
            @Override
            public void onSuccess(CCBaseBean ccBaseBean) {
                dismissProgress();
                showToast("join room success");
            }

            @Override
            public void onFailure(int errCode, String errMsg) {
                dismissProgress();
                showToast(errMsg);
            }
        });
```
### 3.6 预览本地流

下面的代码是将本地相机渲染出来：
```java
@OnClick(R.id.id_preview)
    void preview() {
        if (mLocalStream != null) {
            try {
                mLocalStream.attach(mLocalRenderer);
                mPreviewBtn.setEnabled(false);
            } catch (StreamException ignored) {
            }
        }
    }
```
### 3.7 开始直播

下面是开始直播代码：
```java
    void start() {
        mAtlasClient.startLive(new CCAtlasCallBack<Void>() {
            @Override
            public void onSuccess(Void aVoid) {
                showToast("start live success");
            }

            @Override
            public void onFailure(int errCode, String errMsg) {
                showToast("start live failed [ " + errMsg + " ]");
            }
        });
    }
```

### 3.8 结束直播

下面代码是结束直播：
```java
 @OnClick(R.id.id_stop)
    void stop() {
        mAtlasClient.stopLive(new CCAtlasCallBack<Void>() {
            @Override
            public void onSuccess(Void aVoid) {
                showToast("stop live success");
            }

            @Override
            public void onFailure(int errCode, String errMsg) {
                showToast("stop live failed [ " + errMsg + " ]");
            }
        });
    }

```

### 3.8 切换摄像头

下面是切换摄像头代码：
```java
 @OnClick(R.id.id_switch)
    void switchCamera() {
        mAtlasClient.switchCamera(new CCAtlasCallBack<Boolean>() {
            @Override
            public void onSuccess(Boolean aBoolean) {
                isFront = aBoolean;
                mLocalRenderer.setMirror(isFront);
            }

            @Override
            public void onFailure(int errCode, String errMsg) {

            }
        });
    }
```
### 3.9 观看端下麦

观看端停止向atlas推流，并切换本地输出流为rtmp流：
```java
mAtlasClient.unpublish(new CCAtlasCallBack<CCStream>() {

            @Override
            public void onSuccess(CCStream ccStream) {
                dismissProgress();
                showToast("unpublish Success");
                try {
                    ccStream.attach(mLocalRenderer);
                    lianmaiStop = ccStream;
                } catch (StreamException e) {
                    e.printStackTrace();
                }
                isLive = false;
                mlianmai_normal.setVisibility(View.VISIBLE);
                mlianmai_pressed.setVisibility(View.GONE);
                mlianmai_pressed.setEnabled(true);
                isVideoSurface = true;
                status = true;
            }

            @Override
            public void onFailure(int errCode, String errMsg) {
                dismissProgress();
                showToast(errMsg);
            }
        });
```
## 4.功能使用

### 4.1 获取流状态
```java
getConnectionStats(stream, new CCAtlasCallBack<ConnectionStatsWrapper>() {
              @Override
              public void onSuccess(ConnectionStatsWrapper connectionStatsWrapper) 
             {
              }

            @Override
            public void onFailure(int errCode, String errMsg) {

           }
        });
```
### 4.2 获取直播间的列表
```java
 mAtlasClient.liveList(1, new CCAtlasCallBack<LiveListSet>() {
            @Override
            public void onSuccess(final LiveListSet mLiveListSet) {
                dismissProgress();
                runOnUiThread(new Runnable() {
                    @Override
                    public void run() {
                        mListAdapter.bindDatas(mLiveListSet.getLiveListSet());
                        mListAdapter.notifyDataSetChanged();
                    }
                });
            }

            @Override
            public void onFailure(int errCode, String errMsg) {
                dismissProgress();
            }
        });
```
## 5.API查询
Doc目录打开index.html文件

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
最好还是使用最高的版本使用建议一，由于需要和服务端兼容，目前支持的io.sokcet版本最高是0.8.3。
