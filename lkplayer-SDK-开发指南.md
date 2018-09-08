#  概述
lkplayer是基于ijkplayer项目二次封装的视频播放器UISDK，只需简单集成并可迅速拥有一款自己的多功能播放器。
它是一个适用于 Android 的 RTMP 直播播放 SDK，可高度定制化和二次开发。特色是同时支持 H.264 软编／硬编和 AAC 软编／硬编。主要是支持RIMP、HLS、MP4、M4A等视频格式的播放。

ijkplayer是Bilibili基于ffmpeg开发并开源的轻量级Android/iOS视频播放器，支持播放本地网络视频，也支持流媒体播放。FFmpeg的是全球领先的多媒体框架，能够解码，编码， 转码，复用，解复用，流，过滤器和播放大部分的视频格式。它提供了录制、转换以及流化音视频的完整解决方案，包含了非常先进的音频/视频编解码库libavcodec。

# 主要功能

* 支持HTTPS

* 支持倍速

* 支持投屏

* 支持播放出错尝试重连；

* 支持多种分辨率流的切换播放；

* 支持边播边缓存，可以多种分辨率下载

* 支持视频源切换，可设置流畅、清晰、高清、超清和1080p等5种视频源；

* 支持触屏控制，竖直方向左边控制亮度，右边控制声音，水平方向控制播放进度；

* 支持记录上次播放进度的跳转功能；

* 支持视频宽高比例设置， 包括1:1 拉伸，全屏，裁剪等4种

* 支持沉浸式全屏播放，隐藏状态栏和虚拟键 ；

* 支持竖屏和横屏的切换，其实就是小屏和全屏的切换，提供了重力感应来切换竖横屏功能；

* 支持弹幕功能，包括发射弹幕和弹幕基本样式设置：大小、颜色和类型(顶部、底部和滚动弹幕)

# demo演示

![demo演示](https://raw.githubusercontent.com/leku-studio/lkplayer/master/imgs/demo.gif)

# demo APK下载

[demo APK 下载](https://raw.githubusercontent.com/leku-studio/lkplayer/master/apk/app-debug.apk)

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

# 探究原理

  **基本原理**

   TODO

# 三端一体化，平台化

* 网页：支持在线生成APP，一键生成AP
* 服务端：提供一套数据源接口框架
* 客户端：APP支持播放视频

# 关注

官方微博：TODO

官方网站/论坛：TODO

官方交流QQ群：TODO

# Who is using VirtualAPK?

1. 韩剧TV
2. 万能影视
3. 影视大全

# License
Copyright (c) 2018 LEKUTECH

Licensed under LGPLv2.1 or later

# 更新说明
  待续


# 相关技术文章

## ijkplayer相关文档

* [ijkplayer gitHub](https://github.com/Bilibili/ijkplayer)

* [Android ijkplayer的使用解析](https://blog.csdn.net/huaxun66/article/details/53401231)

## FFmpeg相关文档

* [FFmpeg的使用](https://www.jianshu.com/p/7ed3be01228b)

* [FFmpeg 基本用法](https://blog.csdn.net/danielpei1222/article/details/61916435)

* [FFmpeg使用小结](https://blog.csdn.net/qq_36688143/article/details/79162121)

