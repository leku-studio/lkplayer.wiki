#  概述
lkplayer 是一个基于ijkplayer封装的轻量级视频播放器SDK，只需简单集成并可迅速拥有自己的一款多功能播放器。ijkplayer是一个基于FFmpeg的轻量级Android/iOS视频播放器。FFmpeg的是全球领先的多媒体框架，能够解码，编码， 转码，复用，解复用，流，过滤器和播放大部分的视频格式。它提供了录制、转换以及流化音视频的完整解决方案，包含了非常先进的音频/视频编解码库libavcodec。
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

# 三端一体化，平台化

* 网页：支持在线生成APP，一键生成AP
* 服务端：提供一套数据源接口框架
* 客户端：APP支持播放视频

# 关注

官方微博：

官方网站/论坛：

官方交流QQ群：

# 更新说明
  待续



