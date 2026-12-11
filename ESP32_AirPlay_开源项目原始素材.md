# ESP32 AirPlay 开源项目调研

开源固件 · 社区指标 · 音质反馈 · 技术方案（联网核对版）

数据采集 / 联网核对：2026 年 12 月 11 日

本篇聚焦可在 ESP32 / ESP32-S3 上实现 AirPlay 接收的开源固件与组件；另附两个非 AirPlay 的 ESP32 音频对照库，仅作生态参照。GitHub 指标为 2026-12-11 公开接口实时拉取，定性反馈来自官方文档、Home Assistant / Lyrion 社区与第三方项目点评。

## 一、开源项目指标总览（GitHub 公开接口，2026-12-11）

| 仓库 | Star | Fork | 贡献者 | 开放Issue | 语言 | 建仓 | 最近提交 | 协议 | 定位 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| airplay-esp32 | 767 | 144 | 19 | 16 | C | 2026-01-22 | 2026-12-09 | GPL-3.0 | AirPlay 2 接收固件 |
| squeezelite-esp32 | 2285 | 247 | 25 | 80 | C | 2019-05-21 | 2026-10-15 | NONE | 多协议播放器（含 AirPlay 1） |
| ESP32-A2DP | 2827 | 405 | 30 | 5 | C++ | 2020-03-27 | 2026-11-27 | Apache-2.0 | 蓝牙 A2DP 库（对照） |
| ESP32-audioI2S | 1742 | 430 | 30 | 15 | C++ | 2018-10-28 | 2026-12-09 | GPL-3.0 | 网络流/SD 播放库（对照） |

注：贡献者数取自 GitHub contributors 端点（按前 30 分页口径）；协议未声明者商用需自行核对子组件授权。

## 二、主调研开源项目详录

### 2.1 rbouteiller/airplay-esp32（AirPlay 2 接收固件）

- 定位与指标：C 语言 ESP-IDF 固件，把 ESP32/S2/S3/C5 加一块廉价 DAC 变成 AirPlay 2 接收音箱；767 Star、144 Fork、19 位贡献者，2026-01-22 建仓，最近提交 2026-12-09，GPL-3.0；topics：airplay / airplay-receiver / airplay2 / esp-idf / esp32。
- 音质表现：软件解码 AAC / ALAC，I2S 输出到 PCM5102A、ES8311、TAS57xx/58xx 等 DAC；SNR 与动态范围由后端芯片及板级电源决定，布线供电良好时听感干净。弱 WiFi 或缓冲不足会抖动断续；廉价 DAC 与噪声电源表现为底噪大、声音偏薄。
- 社区好评：原生 AirPlay 2，控制中心与任意 AirPlay App 直现；PTP 多房间同步；浏览器直刷固件、无需工具链；向下兼容 AirPlay 1；2026 年下半年提交活跃度快速抬升，是当前 ESP32 上最受关注的 AirPlay 2 实现。
- 社区吐槽：编译/板级配置门槛高；强依赖 PSRAM（推荐 S3）；协议属逆向实现，存在 iOS 版本兼容风险；GPL-3.0 限制商用；一块板一个音箱，AirPlay 2 之外无自建多声道分组。
- 技术方案：ESP-IDF / PlatformIO；WiFi + AirPlay 2 逆向协议 + PTP 时间同步；后端 I2S / S/PDIF / USB；内置 EQ、限幅器与 44.1→48 kHz 重采样。协议层从零重实现 SRP 配对、FairPlay、TLV8 与 RTSP/HAP 握手。
- 联网补充要点：仅支持 2.4GHz 网络（ESP32-C5 为双频）；纯 WPA3 网络不兼容，需 WPA2 或混合模式；接收端与发送端须在同一子网；Windows 发送端（如 TuneBlade）多走 AirPlay 1 的实时 ALAC/UDP，与 iOS AirPlay 2 路径不同；多房间 PTP 同步对网络抖动敏感，不同 iPhone 型号表现有差异，目前无法配置完全消除；接显示屏时双核固件须把显示任务留在 core0，core1 专供音频。
- 官方文档：rbouteiller.github.io/airplay-esp32；仓库主题含 airplay-receiver、esp-idf。

### 2.2 sle118/Squeezelite-ESP32（多协议播放器，含 AirPlay 1）

- 定位与指标：ESP32 上的 Squeezelite 移植，2285 Star、247 Fork、25 位贡献者，2019-05-21 建仓，最近提交 2026-10-15，仓库协议未声明，C 语言；以 LMS（Lyrion Music Server，原 Logitech Media Server）为服务端。
- 音质表现：支持 AirPlay 1（RAOP）、LMS 串流、蓝牙、Spotify Connect，可解 ALAC / AAC / FLAC；协议成熟、缓冲管理稳，但 AirPlay 1 无原生 AirPlay 2 的 PTP 同步。无 PSRAM 时高码率流易卡顿，供电不良会引入底噪。内部精度：16 位核心最高 192kHz（较吃 CPU），32 位模式最高 96kHz。
- 社区好评：多协议合一、多房间同步可靠；网页安装器与 OTA 易用；2019 年起长期维护，面向 LMS 老玩家圈子固定；论坛用户反馈多房间同步无需手动调校、稳定性优于部分商用 Sonos。
- 社区吐槽：仅 AirPlay 1，新 iOS 兼容性下降；固件体积大、需 PSRAM；配置涉及 NVS 参数、JSON 按键与 GPIO 映射，对新手易出错；非 LMS 模式（AirPlay/Spotify）被视为外挂附加，可靠性与功能对等性弱于 LMS 主路径；ESP32 资源紧张，高采样率与屏幕同时使用吃力；许可证不明确，商用需谨慎。
- 技术方案：ESP-IDF；WiFi（为主）+ 蓝牙；I2S / S/PDIF，也可蓝牙发声；可向 UPnP、Sonos、ChromeCast、AirPlay 设备输出；Spotify Connect 依赖第三方 cspot 库，有账号限制。

### 2.3 ESPHome 第三方 AirPlay 2 / RAOP 组件

- 音质表现：底层复用 airplay-esp32 等开源库，解码与模拟指标随底层库及外接 DAC；封装层可配置音量与 EQ。不同维护分支质量不一，部分分支时钟处理粗糙，可能出现间歇性爆音。
- 社区反馈：依托 Home Assistant 生态，使用者基数大；属第三方非官方、分散维护。好评：YAML 几行配置、原生接入 HA 媒体 API、带元数据/状态/掉线调试传感器；吐槽：随 IDF / ESPHome 版本更新易失效，问题排查困难。
- 技术方案：ESPHome（基于 ESP-IDF）；封装逆向 AirPlay 2 / RAOP 库；I2S 输出。代表分支：jptrsn/esphome-raop（由 RAOP 接收器组件 fork 重做，原生融入 ESPHome media 体系，不抢占 I2S 总线）。

## 三、对照开源库（非 AirPlay，生态参照）

### 3.1 pschatzmann/ESP32-A2DP（蓝牙 A2DP 库）

- 指标：2827 Star / 405 Fork / 30 贡献者，最近提交 2026-11-27，Apache-2.0，C++。
- 经典蓝牙 A2DP 接收，SBC / AAC 软件解码，I2S 输出；Arduino / PlatformIO / ESP-IDF 通用，上手简单、教程与成品板多。短板：AAC 支持版本差异大；WiFi 与蓝牙共存易引入噪声；无原生多房间同步；ESP32-S3 无经典蓝牙，跑不了传统 A2DP；不含 AirPlay。

### 3.2 schreibfaul1/ESP32-audioI2S（网络流 / SD 播放库）

- 指标：1742 Star / 430 Fork / 30 贡献者，最近提交 2026-12-09，GPL-3.0，C++。
- Arduino 多核库，从 SD 卡或网络经 I2S 播放音频/流，支持 MP3/AAC/FLAC/Opus/Vorbis/WebRadio 等；功能丰富、示例多；偏底层，需自行搭建接收链路，不是 AirPlay 方案，无线稳定性依赖上层实现。

## 四、社区活跃度与对比图

![图1](images/image1.png)

图1 主调研 AirPlay 项目近 12 个月提交活跃度

![图2](images/image2.png)

图2 主调研 AirPlay 项目社区指标对比

## 五、共性技术要点

- 解码能力：ESP32 系列无通用硬件音频解码器，ALAC/AAC 全部软件解码；原版 ESP32 资源紧张，ESP32-S3 + PSRAM 是稳定跑 AirPlay 2、ALAC 与多房间同步的社区共识优选。
- 网络约束：AirPlay 走 WiFi，2.4GHz 拥挤时高码率流易卡顿；支持网口的板卡优先有线；接收端与发送端需同子网。
- 协议风险：所有 ESP32 AirPlay 方案均基于逆向工程，无苹果官方授权；苹果更新握手/加密后，小卖家与个人开发者难以及时跟进修复；GPL 类库用于商业分发需遵守对应许可。

## 六、数据来源

- GitHub 公开接口：rbouteiller/airplay-esp32、sle118/squeezelite-esp32、pschatzmann/ESP32-A2DP、schreibfaul1/ESP32-audioI2S（Star/Fork/贡献者/Issue/提交记录，2026-12-11 拉取）。
- 项目文档：rbouteiller.github.io/airplay-esp32（含 Troubleshooting 网络/延迟/多房间条目）、sle118 Squeezelite-ESP32 文档与安装器。
- 社区点评：Home Assistant 社区 ESPHome AirPlay 组件帖、Lyrion(LMS) 论坛 Squeezelite-ESP32 专帖、open-awesome / finds.dev / ESP32 调查手册等第三方项目介绍。

注：Star/Fork 等随时间变动；评价为公开社区观点归纳，非实验室基准测量。
