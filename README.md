# CarTV — CarPlay 车载 IPTV 播放器 / CarPlay IPTV Player

## 中文

CarTV 是一款面向 iPhone 的 IPTV 播放器：在手机上管理直播源与频道，连接 CarPlay 后可直接在车机屏播放；未连接车机时也可以在手机本机播放。支持普通直播频道与电影/点播类 HLS 源。

### 下载与安装

1. 打开 [Releases](https://github.com/DDredlou/CarTV-Releases/releases/latest)，下载最新的 `CarTV.ipa`。
2. 该 IPA 为**未签名包**（iOS 14.0 及以上），不能直接安装。
3. **强烈建议使用 TrollStore（巨魔）安装**：直接导入 IPA 即可，无需签名，并能保留 CarPlay 所需的原始权限。
4. **自签需要特殊证书，一般不可用**：普通个人 / 企业 Apple ID 自签无法授予 CarPlay 相关 Entitlements，通常会出现能装上、能本机播放，但车机不识别或无法连接 CarPlay 的情况。除非你拥有可用的特殊证书或越狱环境，否则不要使用普通自签。
5. 安装后打开 App，在「源管理」中添加 m3u / m3u8 直播源，或导入单条播放地址。

> 仅提供播放器本体，不内置任何直播源；请自行准备合法可用的直播源。

### 主要功能

- **双播放内核**：系统 AVPlayer（硬解）与 MobileVLCKit（VLC 内核），支持「自动 / 硬解 / 解码」三种档位；自动档 HLS 优先系统播放器，失败自动回退 VLC，其他协议（RTSP/RTMP/UDP/TS/MKV 等）直接走 VLC。
- **直播源管理**：支持网络 m3u/m3u8 链接、粘贴 m3u 全文、单频道直存；支持分组、台标、`地址|User-Agent=...&Referer=...` 请求头；支持增量更新、定时自动刷新（仅 WiFi）、源排序与频道/分组自定义顺序。
- **点播 / 电影源**：自动识别有限时长或带 ENDLIST 的点播 HLS，显示进度条、支持拖动与从头播放，并按频道保存续播进度；中断重连、回退 VLC 或内核重启后自动恢复播放位置。
- **CarPlay 车机端**：车机列表（收藏 / 最近 / 分组折叠）、播放信息浮层、静音 / 重连、错误卡片；点播模式下进度条可点按/拖动跳转并自动隐藏。
- **媒体按键**：接管车机方向盘/中控及锁屏的上一曲/下一曲按键，默认切换上/下一个频道，可在设置页自定义为随机播放、上/下一个收藏、播放/暂停、重连、静音、停止播放、快退/快进 15 秒（快进快退仅点播生效）等。
- **播放守护**：起播超时、首帧看护、直播守护（画面卡住自动重连）、失败自动重试、音画同步偏移、低延迟缓冲、后台/纯音频播放。
- **版本提示**：有新版本时，设置页底部的版本号会与绿色「有新版本」交替显示，仅作提示，不会自动下载或安装。
- **多语言与调试**：支持中文 / English；调试模式下提供 App 内运行日志。

---

## English

CarTV is an IPTV player for iPhone. Manage your playlists and channels on the phone, then play them directly on the CarPlay display when connected — local playback on the phone also works without CarPlay. Both live channels and movie/VOD-style HLS streams are supported.

### Download & Installation

1. Open [Releases](https://github.com/DDredlou/CarTV-Releases/releases/latest) and download the latest `CarTV.ipa`.
2. This IPA is **unsigned** (iOS 14.0+). It cannot be installed directly.
3. **TrollStore is strongly recommended**: import the IPA directly — no signing required, and the original CarPlay entitlements are preserved.
4. **Self-signing requires a special certificate and generally does not work**: a normal personal or enterprise Apple ID certificate cannot grant the CarPlay-related entitlements. The app may install and play locally, but CarPlay will usually not recognize it or fail to connect. Do not use ordinary self-signing unless you have a working special certificate or a jailbroken environment.
5. After installation, add an m3u / m3u8 playlist in "Sources", or import a single stream URL.

> This package provides the player only. No playlists or streams are included; please use your own legal IPTV sources.

### Features

- **Dual playback engines**: system AVPlayer (hardware decoding) and MobileVLCKit (VLC engine), with Auto / Hardware / VLC modes. In Auto mode, HLS tries AVPlayer first and falls back to VLC; other protocols (RTSP/RTMP/UDP/TS/MKV, etc.) go directly to VLC.
- **Playlist management**: network m3u/m3u8 URLs, pasted m3u text, or single-channel entries; groups, logos, and `URL|User-Agent=...&Referer=...` headers; incremental updates, scheduled refresh (Wi-Fi only), and custom ordering for sources, channels, and groups.
- **VOD / movie streams**: automatically detects finite-duration or ENDLIST HLS streams as VOD, with a seekable progress bar, restart-from-beginning, and per-channel resume position; playback position is restored after reconnects, VLC fallback, or engine restart.
- **CarPlay**: channel list (favorites / recent / collapsible groups), playback info overlay, mute / reconnect, error card; in VOD mode the progress bar supports tap/drag seeking and auto-hides.
- **Media keys**: takes over previous/next track controls on the steering wheel, head unit, and lock screen — defaults to previous/next channel, customizable in Settings to shuffle, previous/next favorite, play/pause, reconnect, mute, stop, or seek back/forward 15 seconds (seeking applies to VOD only).
- **Playback guard**: startup timeout, first-frame watchdog, live guard (auto-reconnect when the picture freezes), automatic retry, audio/video sync offset, low-latency buffer, background and audio-only playback.
- **Update notice**: when a newer version exists, the version label at the bottom of Settings alternates with a green "New version available" notice. It is only a notice — no automatic download or installation.
- **Localization & diagnostics**: Chinese / English UI, with an in-app log viewer in debug mode.
