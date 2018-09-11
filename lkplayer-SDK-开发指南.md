#  概述
lkplayer是基于ijkplayer项目二次封装的视频播放器UISDK，只需简单集成并可迅速拥有一款自己的多功能播放器。
它是一个适用于 Android 的 RTMP 直播播放 SDK，可高度定制化和二次开发。特色是同时支持 H.264 软编／硬编和 AAC 软编／硬编。主要是支持RIMP、HLS、MP4、M4A等视频格式的播放。

ijkplayer是Bilibili基于ffmpeg开发并开源的轻量级Android/iOS视频播放器，支持播放本地网络视频，也支持流媒体播放。FFmpeg的是全球领先的多媒体框架，能够解码，编码， 转码，复用，解复用，流，过滤器和播放大部分的视频格式。它提供了录制、转换以及流化音视频的完整解决方案，包含了非常先进的音频/视频编解码库libavcodec。

# 主要功能

* 基于ijkplayer封装的视频播放器界面,支持 RTMP , HLS (http & https) , MP4,M4A 等；

* 支持倍速

* 支持投屏

* 支持HTTPS

* 支持播放出错尝试重连；

* 支持记录上次播放进度的跳转功能；

* 支持边播边缓存，可以多种分辨率下载

* 支持沉浸式全屏播放，隐藏状态栏和虚拟键 ；

* 支持视频宽高比例设置， 包括1:1 拉伸，全屏，裁剪等4种

* 支持视频源切换，可设置流畅、清晰、高清、超清和1080p等5种视频源；

* 支持触屏控制，竖直方向左边控制亮度，右边控制声音，水平方向控制播放进度；

* 支持竖屏和横屏的切换，其实就是小屏和全屏的切换，提供了重力感应来切换竖横屏功能；

* 支持弹幕功能，包括发射弹幕和弹幕基本样式设置：大小、颜色和类型(顶部、底部和滚动弹幕)

# demo演示

![demo演示](https://raw.githubusercontent.com/leku-studio/lkplayer/master/imgs/demo.gif)

# demo APK下载

[demo APK 下载](https://raw.githubusercontent.com/leku-studio/lkplayer/master/apk/app-debug.apk)

## 常用方法
|方法名|描述
|---|---
|setVideoPath(String path)| 设置视频路径
|setVideoURI(Uri uri)| 设置视频URI。（可以是网络视频地址）
|toggleAspectRatio()| 改变视频缩放状态
|stopPlayback() | 停止视频播放，并释放资源。
|setMediaController(IMediaController controller)| 设置媒体控制器。
|setOnPreparedListener(IMediaPlayer.OnPreparedListener l) | 注册一个回调函数，在视频预处理完成后调用。在视频预处理完成后被调用。此时视频的宽度、高度、宽高比信息已经获取到，此时可调用seekTo让视频从指定位置开始播放
|setOnCompletionListener(IMediaPlayer.OnCompletionListener l) | 播放完成回调
|setOnErrorListener(IMediaPlayer.OnErrorListener l)| 播放错误回调
|setOnInfoListener(IMediaPlayer.OnInfoListenerl) | 事件发生回调
|getDuration() | 获取总长度
|getCurrentPosition() | 获取当前播放位置 
|seekTo(long msec) | 设置播放位置。单位毫秒
|isPlaying() | 是否正在播放
|getBufferPercentage() | 获取缓冲百分比
|start()| 开始
|pause()| 暂停
|...| ...


# 使用步骤
**Step1. 在project的build.gradle添加如下代码**
    
    allprojects {
        repositories {
            ...
            maven { url "https://jitpack.io" }
        }
    }

    dependencies{
       compile 'com.leku.lkplayer:lkplayer :1.1.0'  //最新版本
    }
**Step 2.添加权限到你的 AndroidManifest.xml**
    
    <uses-permission android:name="android.permission.INTERNET" /> 
    <uses-permission android:name="android.permission.WAKE_LOCK" />
    <uses-permission android:name="android.permission.wRITE_EXTERNAL_STORGE" />

**Step 3. 在Application 中初始化**

    @Override
    public void onCreate() {
      super.onCreate();
      // 初始化网络
      RetrofitHelper.setNetwork(new NetworkImpl());
      ImageHelper.setLoader(new ImageLoaderImpl());
      LkDownloadHelper.Companion.getInstance().init();
    }

**Step4. 进入SDK首页**
    
    //参数title: 标题(电影/电视剧/动漫等) tid：对应的id
    VideoCategoryActivity.Companion.launch(context, title, tid));

# 模块功能
**分类模块**
   
   根据前面传的tid参数，展示对应的视频

**搜索模块**

  支持历史记录，热门搜索

**视频详情**

   支持锁屏 ，全屏 ，切换资源 ，倍速 ，选集 ，投屏

**缓存模块**
   
  支持缓存，断点续传

# 探究播放流程

   ## lkplayer是如何播放视频的
   lkplayer 每一次播放视频都是通过创建LkMediaplayer，然后赋值到一个接口类上，这里初始化的时候可以挑选解码的类型，我们采用的是硬解的方式，有点解码速度快。

1.初始化LkMediaplayer   

      // init player  加载native底层库
    
      IjkMediaPlayer.loadLibrariesOnce(null);

      IjkMediaPlayer .native_setLogLevel(IjkMediaPlayer.IJK_LOG_DEBUG);
 
第一句话是加载三个重要的so文件，从下面几个loadLibrary看出来，是基于FFmpeg、SDL底层实现的。

    public static void loadLibrariesOnce(IjkLibLoader libLoader) {
        Class var1 = IjkMediaPlayer.class;
        synchronized(IjkMediaPlayer.class) {
            if(!mIsLibLoaded) {
                if(libLoader == null) {
                    libLoader = sLocalLibLoader;
                }
            libLoader.loadLibrary("ijkffmpeg");
            libLoader.loadLibrary("ijksdl");
            libLoader.loadLibrary("ijkplayer");
            mIsLibLoaded = true;
        }
    }


第二句话调用了一个native方法

    public static native void native_setLogLevel(int var0);

2.开启硬解码

    ijkMediaPlayer.setOption(IjkMediaPlayer.OPT_CATEGORY_PLAYER, "mediacodec", 1);
    IMediaPlayer mMediaPlayer = null;
    mMediaPlayer = ijkMediaPlayer;
3.设置uri，可以是rtmp，rtsp，http等，native ffplay代码中会根据该uri匹配不同的流媒体协议，具体参考ffplay。 支持本地和网络视频。

    if (mVideoPath != null){
        mVideoView.setVideoPath(mVideoPath);
    } else if (mVideoUri != null) {
        mVideoView.setVideoURI(mVideoUri);
    }
           
4.分析网络视频源：接着openVideo()

    //先创建播放器 
    mMediaPlayer = createPlayer(mSettings.getPlayer());
    
    //接着是播放器的相关设置诸如:
    mMediaPlayer.setOnPreparedListener(mPreparedListener);
    mMediaPlayer.setOnVideoSizeChangedListener(mSizeChangedListener);
    mMediaPlayer.setOnCompletionListener(mCompletionListener);
    mMediaPlayer.setOnErrorListener(mErrorListener);
    mMediaPlayer.setOnInfoListener(mInfoListener);
    mMediaPlayer.setOnBufferingUpdateListener(mBufferingUpdateListener);
    ...

5.设置播放源，会调用tv.danmaku.ijk.media.player.setDataSource()

    protected void setDataSource() throws IOException {
        String scheme = mUri.getScheme();
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.M &&
                mSettings.getUsingMediaDataSource() &&
                (TextUtils.isEmpty(scheme) || scheme.equalsIgnoreCase("file"))) {
            IMediaDataSource dataSource = new FileMediaDataSource(new File(mUri.toString()));
            mMediaPlayer.setDataSource(dataSource, 10 * 1000L);
        } else if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.ICE_CREAM_SANDWICH) {
            mMediaPlayer.setDataSource(mAppContext, mUri, 10 * 1000L, mHeaders);
        } else {
            mMediaPlayer.setDataSource(mUri.toString(), 10 * 1000L);
        }
    }

6.开始播放

    mVideoView.start();
    //调用
    tv.danmaku.ijk.media.player.IMediaPlayer#start

这里java层就结束了，进入c底层，其实从加载native底层库开始就进入c底层了，可参考[ijkplayer c底层分析](http://bernoulli.iteye.com/blog/2328641)

# 三端一体化，平台化

* 网页：支持在线生成APP，一键生成APP
* 服务端：提供一套数据源接口框架
* 客户端：APP支持播放视频

# 关注

官方微博：TODO

官方网站/论坛：TODO

官方交流QQ群：TODO

# Who is using lkplayer SDK?

1. 韩剧TV
2. 万能影视
3. 影视大全

# License
Copyright (c) 2018 LEKUTECH

Licensed under LGPLv2.1 or later

# 更新说明
  待续