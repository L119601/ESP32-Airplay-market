# ESP32 AirPlay 市场成品调研

在售商品 · 价格渠道 · 销量热度 · 用户反馈（联网核对版）

数据采集 / 联网核对：2026 年 12 月 11 日

本篇整理市面在售、基于 ESP32/ESP32-S3 的 AirPlay 音频成品与创客硬件；另列采用应用处理器的成熟品牌作为非 ESP32 对照。价格为 2026-12-11 公开挂牌价，随促销波动；ESP32 类产品普遍不披露精确销量，热度以公开付款人数、评价条数、累计订单与渠道量级估计。

## 一、ESP32 路线成品明细

### 1.1 成品总表

| 产品 / 类别 | 主控与硬件 | 固件 / 协议 | 公开价格 | 渠道 / 销量热度 | 音质与口碑要点 |
| --- | --- | --- | --- | --- | --- |
| 国内白牌接收盒 | ESP32；MAX98357A 或仿 PCM5102 | 闭源；蓝牙 A2DP，部分支持 AirPlay 1 | 蓝牙接收板约 ¥17–24；PCM5102 解码板约 ¥72–228；DAC 模块 1688 批发 ¥6.9–12 | 淘宝单品多标注“已售 100 以内件”，评分 4.8–5.0；头部老音响蓝牙接收器 2000+ 人付款；纯 AirPlay 成品国内电商几乎无独立爆款 | 合格板 DR 约 90–100dB；低价板滤波差、底噪高、大音量失真、听感单薄。好评：便宜、即插即用；吐槽：无固件更新、延迟不稳、品控波动大。 |
| 国内工作室 AirPlay2 盒 | ESP32-S3；PCM5102A / ES8311 | 基于逆向 AirPlay 2 二次修改；WiFi | 约 ¥80–150 | 多为短视频/创客小店零星成交，国内电商未见公开爆款，无官方精确销量披露 | 做工合格者底噪可控；廉价版本电源简化、底噪明显。好评：老功放改造方便、原生 AirPlay 2；吐槽：iOS 更新后可能断连/搜不到、长期维护弱、售后少。 |
| RASPIAUDIO Muse MnCast（海外） | ESP32-WROVER；32bit/384kHz DAC，模拟口 + 光纤（mini-TOSLINK） | 预装 Squeezelite；AirPlay 1 + 蓝牙 4.2 LE + LMS，支持 Home Assistant | €37.90 不含税；黑壳版 €44.90（原价 €54.90） | 官网评分 5.0；官网与 Amazon 渠道小众稳定出货，无公开销量数字 | 板级设计较规范，电源与时钟处理优于白牌，属入门串流而非高端 Hi-Fi。好评：1.3 寸单色 OLED、旋钮按键、红外遥控、SD 卡、USB-C、RGB LED，开箱体验好、固件更新渠道清晰；吐槽：仅 AirPlay 1、价格偏高、售后响应有限。 |
| SqueezeAMP 开源板（海外） | ESP32；TAS5756 D 类功放 + 线路/SPDIF | Squeezelite-ESP32；AirPlay 1 + 蓝牙 + LMS | 论坛成本价小批量，数十美元级；同类 WONDOM TAS5756 板约 $30 起 | LMS 论坛内小批量订购，无公开销量与评分 | 面向 LMS 玩家的一体化板，同步稳定；模拟表现取决于配套电源与音箱。TAS5756：2×30W@4Ω(19V)，I2S 输入，SNR 约 102dB。好评：contributors 主导、按成本价供货、同步可用；吐槽：功能偏老、无完整遥控生态。 |
| 乐鑫 Lyra 系列开发板（海外/B端） | ESP32-WROVER-E（4MB flash + 8MB PSRAM）；ES8311 codec + ES7243 ADC + NS4150 功放 | ESP-ADF；AirPlay 需自行移植开源库 | 开发板约 $18 起（按型号）；LyraT-Mini 定位参考价约 $18 | 以 B 端方案商、开发者采购为主，零售销量低；嵌入式开发者圈子有讨论热度 | 官方参考设计，Codec 指标一致性好；24bit/192kHz、3W/4Ω 单声道；定位语音 + 音乐，非专门调音的串流成品。好评：官方支持、例程与英文文档完善；吐槽：出厂不带 AirPlay、二次开发工作量大、价格偏高。 |

### 1.2 Sonocotta 开放硬件板（海外，ESP32 / S3）

固件基于 Squeezelite 或 rbouteiller/airplay-esp32，AirPlay 1/2 + 蓝牙（仅原版 ESP32 带经典蓝牙，S3 无）；浏览器 web-installer 直刷，支持接入 Home Assistant。

| 型号 | 输出 / 功放 | DAC / DSP | 公开价格 | 渠道 |
| --- | --- | --- | --- | --- |
| Louder-ESP32-Mini | 1×3.5W / 1×45W | TAS5805M，全 DSP；ESP32-S3 8MB PSRAM | $15（批量 $12） | Tindie / Elecrow / Lectronz |
| Loud-ESP32-S3 | 2×5W | 可选 OLED | $20 | 同上 |
| Loud Esparagus | 2×5W | —；蓝牙 | $45 | Tindie / Elecrow / Crowd Supply |
| Louder-ESP32-Pro | 2×45W | TAS5825M，全 DSP；可选彩屏，工业级散热；ESP32-S3 8MB PSRAM | $45（批量 $38） | 同上 |
| Louder Esparagus S3 | 2×45W | 全 DSP | $79 | 同上 |
| HiFi Esparagus（线路输出） | line-level | PCM5100 系列 DAC | $45（批量 $40） | Tindie / Lectronz / Elecrow / Crowd Supply |
| Esparagus Echo Solo / Duo | 语音控制边端板 | ESP32-S3，ESPHome | Solo $35（$30）；Duo $45（$40） | Tindie / Lectronz / Elecrow |

- 店铺公开数据：Sonocotta 自 2022-01-30 起在 Tindie 累计 3,161 笔订单，产品评分 4.73（5 星 38 / 4 星 16 / 3 星 3 / 2 星 1 / 1 星 2），波兰发货。
- 好评：硬件与固件开放可重刷、多协议、接入 HA；板级电源/地线/时钟走线优化较好，底噪控制优于普通白牌，声音均衡干净。吐槽：受众窄、出货量小、需一定动手能力、价格高于简易盒。

## 二、非 ESP32 成熟品牌对照（应用处理器方案）

| 品牌 / 型号 | 公开价格 | 渠道 | 规格 / 定位 |
| --- | --- | --- | --- |
| WiiM Mini | $99（美国官网）；欧洲 €109–116；台湾 NT$3,680 | Amazon / 官网 / 欧洲零售 | AirPlay 2 / DLNA / Spotify Connect / TIDAL Connect / Alexa Cast；TI PCM5121 DAC，106dB SNR（部分站点标注 102dB），24bit/192kHz；双频 WiFi5、蓝牙 5.0；3.5mm 模拟 + 光纤输出；69×69×24mm、约 40–48g；无网口、无 Google Cast、非 Roon Ready。Amazon 高销量高评分。 |
| WiiM Amp | $299 | 官网 | 带功放的多房间串流功放，60W/ch @8Ω。 |
| Arylic AirMini | $79 | 官网 / Amazon | 入门 AirPlay 2 适配器，蓝牙 5.3。 |
| Arylic LP10 | ¥759 起（批量阶梯） | 1688 | WiFi/蓝牙/AirPlay2/Cast/Spotify/Tidal。 |
| iEAST OLIO | 欧洲电商在售 | 欧洲零售 | AirPlay 2 多房间串流接收器，双频 WiFi。 |

- 对照小结：成熟品牌主打开箱即用、官方级兼容与持续固件更新；ESP32 方案价格优势明显（海外板卡 $15–79、国内模块数十元），并具备开放、可自托管、多协议合一特点，但在固件长期维护、iOS 兼容性、底噪与稳定性、配套 App 体验上普遍弱于成熟成品。

## 三、市场反馈与价格分布

![图3](images/market-image1.png)

图3 各方案价格带分布

![图4](images/market-image2.png)

图4 各方案端到端延迟区间

![图5](images/market-image3.png)

图5 方案多维能力雷达（5 分制主观评级）

### 3.1 高频好评

- 低成本改造：一块低成本主控加 I2S DAC 即可给老功放/老音箱补上无线能力，无需整套换新。
- 苹果生态体验：AirPlay 在控制中心一键推送，无需额外 App 或账号；AirPlay 2 支持多音箱分组同步。
- 开放可扩展：开源方案可自行刷固件、改硬件、调 EQ，数据本地、可自托管，适合智能家居接入。
- 成熟创客板做工：RASPIAUDIO、Sonocotta 等板级电源与时钟处理优于白牌，配套网页安装器上手门槛低。

### 3.2 高频吐槽与痛点

- 协议兼容风险：逆向实现无官方授权，iOS 大版本更新后可能搜不到、连接失败、断流或同步漂移。
- 无线环境敏感：2.4GHz WiFi 拥挤时高码率流易卡顿；能插网线优先网线。
- 音质下限受硬件制约：低价板电源滤波差、地线与时钟走线简陋，底噪明显、大音量失真、听感单薄；同一 DAC 不同板卡可差 10–20dB DR。
- 配置与维护门槛：DIY 方案需懂接线、固件与网络配置；小卖家固件更新难以为继、售后弱。

## 四、数据来源与口径

- 海外创客：sonocotta.com 各型号定价与规格、Tindie Sonocotta 店铺（累计 3,161 笔订单、4.73 分及评价分布）、elecrow.com 商品页；raspiaudio.com（MnCast 价格、评分与规格）；Lyrion 论坛 SqueezeAMP / WONDOM 功放板讨论。
- 开发板：乐鑫 ESP-ADF 官方文档（ESP32-LyraT-Mini 规格）、espboards.dev 参考价。
- 对照产品：WiiM 官网 / 德国与荷兰零售站 / 台湾官网及 Audio T、Soundium 等第三方规格；Arylic、iEAST 公开页面。
- 国内电商：淘宝 PCM5102/蓝牙接收板挂牌价与“已售/人付款”量级、1688 DAC 模块批发价。

注：价格、销量/付款人数、评分随时间与促销变动；ESP32 类成品多不披露精确销量，表中热度为公开可见量级估计，不构成供应链或采购承诺。
