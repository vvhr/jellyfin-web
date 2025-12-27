# Jellyfin Web 播放器复刻指南 (Vue 3 版)

本文档旨在指导如何使用 Vue 3 复刻 Jellyfin 官方 Web 播放器的核心功能。开发流程按照“能力协商 -> 获取源 -> 播放控制 -> 状态上报 -> 高级功能”的顺序进行。

## 阶段一：构建设备画像 (Device Profile)

在请求播放之前，客户端必须告诉服务器当前浏览器的解码能力。这是决定视频是“直接播放”还是“转码播放”的关键。

### 🎯 开发目标
1.  检测浏览器支持的视频编码 (H.264, HEVC, AV1) 和音频编码 (AAC, MP3, AC3)。
2.  构建符合 Jellyfin API 标准的 `DeviceProfile` 对象。

### 📂 参考源码
*   **核心逻辑**: `src/scripts/browserDeviceProfile.js`
    *   *重点关注*: `profileBuilder` 函数及其内部构建 `DirectPlayProfiles` (直接播放配置) 和 `TranscodingProfiles` (转码配置) 的逻辑。
    *   *辅助函数*: `canPlayHevc`, `canPlayHls`, `getDirectPlayProfileForVideoContainer`。
*   **浏览器检测**: `src/scripts/browser.js`
    *   *作用*: 源码中使用了大量的 `browser.safari`, `browser.chrome` 等标记来处理浏览器特定的兼容性问题。

### 💡 Vue 3 实现建议
编写一个 Composable 函数 `useDeviceProfile()`，在应用初始化时运行一次检测逻辑，生成一个静态的 Profile 对象供后续 API 调用使用。

---

## ⚠️ 关于 Plyr 播放器的特别说明

如果你目前使用的是 **Plyr**，在绝大多数情况下是可以**保留并继续使用**的，但需要进行适配。

### 为什么可以保留？
Plyr 本质上是对 HTML5 `<video>` 标签的一层 UI 封装。Jellyfin 的核心播放逻辑（HLS流处理、进度上报）是直接操作 `<video>` 元素或其数据源的，Plyr 不会干扰这一层。

### 需要做的适配工作
1.  **HLS 集成方式**:
    不要直接把 m3u8 地址传给 Plyr 的 `source`。正确的做法是：
    *   先用 `hls.js` 初始化并绑定到底层的 `<video>` 元素。
    *   **然后再**初始化 Plyr 实例接管 UI。
    *   *参考逻辑*: 查看官方 [Plyr + HLS.js 示例](https://github.com/sampotts/plyr#hlsjs)。

2.  **事件监听**:
    Plyr 会冒泡大部分原生 Video 事件。你可以直接监听 Plyr 实例的 `timeupdate`, `playing`, `pause` 事件来进行 Jellyfin 的状态上报。

3.  **字幕处理**:
    *   **VTT**: 可以直接通过 Plyr 的 `tracks` 配置传入，Plyr 的 UI 能很好地展示。
    *   **ASS/SSA**: Plyr 无法原生渲染特效字幕。你需要禁用 Plyr 的默认字幕 UI，使用 `libass-wasm` 渲染到 Canvas 上，并将 Canvas 覆盖在 Plyr 的视频层之上。

4.  **自定义按钮**:
    Jellyfin 有一些特有功能（如“修改码率”、“媒体信息”）。你需要利用 Plyr 的 API 向控制栏添加自定义按钮来触发这些功能。

---

## 阶段二：获取播放信息 (Playback Info)

拿着设备画像和视频 ID，向服务器询问播放策略。

### 🎯 开发目标
1.  调用 `POST /Items/{Id}/PlaybackInfo` 接口。
2.  解析返回的 `MediaSources`，确定播放方式 (`PlayMethod`)。
3.  构建正确的流媒体 URL（如果是转码，需拼接大量参数）。

### 📂 参考源码
*   **核心逻辑**: `src/components/playback/playbackmanager.js`
    *   *重点函数*: `getPlaybackInfo` (第 415 行左右) 和 `validatePlaybackInfoResult`。
    *   *逻辑*: 观察它如何处理 `MaxStreamingBitrate` 以及如何将 `DeviceProfile` 序列化并通过 POST 请求发送。
*   **参数拼接**: `src/components/playback/playmethodhelper.js` (如果有) 或直接看 `playbackmanager.js` 中构建 URL 的部分。

### 💡 Vue 3 实现建议
创建一个 `PlaybackStore` (Pinia)，存储当前的 `PlaybackInfo` 和 `MediaSource`。如果是转码播放，务必保留 `PlaySessionId`，后续的心跳上报需要用到它。

---

## 阶段三：核心播放器实现 (Core Player)

这是最复杂的 UI 部分，涉及原生 Video 标签与 HLS.js 的结合。

### 🎯 开发目标
1.  实现一个 Vue 组件，包含 `<video>` 标签。
2.  集成 `hls.js` 以支持 `DirectStream` 和 `Transcode` 模式。
3.  处理 URL 鉴权（添加 `api_key` 或 `Authorization` header）。

### 📂 参考源码
*   **播放器实现**: `src/plugins/htmlVideoPlayer/plugin.js`
    *   *重点类*: `HtmlVideoPlayer`。
    *   *重点函数*: `play()` (第 396 行), `setSrcWithHlsJs()` (第 440 行), `setSrcWithFlvJs()` (第 414 行)。
    *   *逻辑*: 仔细阅读 `setSrcWithHlsJs` 中关于 HLS 配置的部分（如 `xhrSetup` 用于处理跨域凭证）。
*   **辅助工具**: `src/components/htmlMediaHelper.js`
    *   *作用*: 包含 HLS 错误处理、销毁播放器实例等通用逻辑。

### 💡 Vue 3 实现建议
不要将播放逻辑写在组件的 `setup` 里，而是封装成 `usePlayerControl(videoElement)`。利用 Vue 的 `ref` 获取 DOM 元素传递给 hls.js。

---

## 阶段四：播放进度与状态上报 (Session Reporting)

让服务器知道“我在看”以及“我看到哪了”，这是断点续播和服务器端 Dashboard 的基础。

### 🎯 开发目标
1.  **开始播放**: 调用 `/Sessions/Playing`。
2.  **进度更新**: 监听 `timeupdate` 事件，定期调用 `/Sessions/Playing/Progress`。
3.  **停止播放**: 页面销毁或切歌时调用 `/Sessions/Playing/Stopped`。

### 📂 参考源码
*   **上报逻辑**: `src/components/playback/playbackmanager.js`
    *   *重点函数*: `reportPlayback` (第 75 行附近)。
    *   *搜索关键词*: `reportPlaybackStart`, `reportPlaybackProgress`, `reportPlaybackStopped`。
*   **事件绑定**: `src/plugins/htmlVideoPlayer/plugin.js`
    *   *重点函数*: `onTimeUpdate`, `onPlaying`, `onPause`。

### ⚠️ 关键注意点
*   **单位转换**: Jellyfin API 使用 **Ticks** 作为时间单位。
    *   `1 秒 = 10,000,000 Ticks`。
    *   上报 `PositionTicks` 时，务必将 `video.currentTime` (秒) 乘以 10,000,000。

---

## 阶段五：字幕渲染 (Subtitles) - *进阶*

如果需要支持 ASS/SSA 特效字幕，仅靠原生标签是不够的。

### 🎯 开发目标
1.  支持 VTT 字幕（原生 `<track>`）。
2.  支持 ASS/SSA 字幕（WebAssembly 渲染）。
3.  支持字幕轨道切换。

### 📂 参考源码
*   **字幕逻辑**: `src/plugins/htmlVideoPlayer/plugin.js`
    *   *重点函数*: `setSubtitleStreamIndex`, `renderSsaAss` (第 1270 行), `renderTracksEvents`。
    *   *外部库*: 源码中使用了 `SubtitlesOctopus` (即 `libass-wasm`)。你需要研究它是如何被动态加载并绑定到 Video 元素上的。

---

## 总结：开发步骤速查表

| 步骤 | 任务名称 | 核心参考文件 | API 接口关键点 |
| :--- | :--- | :--- | :--- |
| **1** | **环境准备** | `src/scripts/browserDeviceProfile.js` | 无 (本地逻辑) |
| **2** | **获取播放源** | `src/components/playback/playbackmanager.js` | `/Items/{Id}/PlaybackInfo` (POST) |
| **3** | **播放器渲染** | `src/plugins/htmlVideoPlayer/plugin.js` | 静态 URL 或 m3u8 地址 |
| **4** | **心跳上报** | `src/components/playback/playbackmanager.js` | `/Sessions/Playing/*` (注意 Ticks 单位) |
| **5** | **字幕支持** | `src/plugins/htmlVideoPlayer/plugin.js` | 字幕流 URL / WASM 渲染器 |
