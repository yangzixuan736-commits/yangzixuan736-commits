<h1>
  <picture>
    <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="./assets/banner-mobile-dark.svg">
    <source media="(max-width: 600px) and (prefers-color-scheme: light)" srcset="./assets/banner-mobile-light.svg">
    <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg">
    <img src="./assets/banner-light.svg" width="100%" alt="木木_build">
  </picture>
</h1>

## `00 /` About

我是 **木木_build**，电子信息工程专业在校生。这里是我的个人工程实验室（Engineering Lab）。

我用 ESP32 做桌面装置和遥控小车，也在开发 Android 铁路地图应用「铁程」。这些项目是我学习嵌入式系统和软件开发的起点。我长期关注机器人、计算机视觉和具身智能。

## `01 /` Selected Projects

### [铁程](https://github.com/yangzixuan736-commits/tiecheng-rail-atlas) · Android 铁路地图

查车次、比较换乘余量，在工作台上编排多日行程。Android 端用 Java 和 WebView 加载本地页面，JavaScript 根据 GTFS 计划时刻绘制运行图。**运行图不提供实时列车位置或晚点信息。**

[应用源码](https://github.com/yangzixuan736-commits/tiecheng-rail-atlas/tree/main/app/src/main) · [构建说明](https://github.com/yangzixuan736-commits/tiecheng-rail-atlas/blob/main/README.md#从源码构建) · [0.18 正式版](https://github.com/yangzixuan736-commits/tiecheng-rail-atlas/releases/tag/v0.18) · [B01 预发布](https://github.com/yangzixuan736-commits/tiecheng-rail-atlas/releases/tag/v0.18-b01)

**发布与验证**　0.18 正式版提供 APK 和 SHA-256 校验文件。发布说明记录了时刻数据与浏览器交互验证，后台通知和耗电仍待真机实测。

### [ESP32 PC Monitor](https://github.com/yangzixuan736-commits/esp32-p08-pc-monitor)

用 Python 的 `psutil` 采集 CPU 和内存占用率，经 USB 串口逐行发送。ESP32 校验后，手机网页每秒从 `/data` 读取一组数值。

[采样脚本](https://github.com/yangzixuan736-commits/esp32-p08-pc-monitor/blob/main/P08_PCMonitor/monitor.py) · [固件源码](https://github.com/yangzixuan736-commits/esp32-p08-pc-monitor/blob/main/P08_PCMonitor/P08_PCMonitor.ino) · [网页面板](https://github.com/yangzixuan736-commits/esp32-p08-pc-monitor/blob/main/P08_PCMonitor/Dashboard.h)

**验证**　文档记录了编译检查，电脑到手机的完整联调实测待补充。

### [ESP32 Ambient Light](https://github.com/yangzixuan736-commits/esp32-p01-ambient-light)

手机连上 ESP32 热点后，可以在网页调色、调亮度。五颗 WS2812B 的常亮、呼吸和追逐效果由板端计算，关闭网页后灯效仍可继续。

[固件源码](https://github.com/yangzixuan736-commits/esp32-p01-ambient-light/blob/main/P01_Ambient/P01_Ambient.ino) · [控制页源码](https://github.com/yangzixuan736-commits/esp32-p01-ambient-light/blob/main/P01_Ambient/Page.h)

**验证**　文档记录了编译检查。网页动画仅供预览，灯带实测待补充。

### [ESP32 Smart Home](https://github.com/yangzixuan736-commits/esp32-p11-smart-home)

这个低压直流实验用“回家”“夜间”“离开”切换灯光和风扇档位。辅助输出只接演示 LED，由板端定时器在约 60 秒后关断。**禁止接入市电或家用电器。**

[固件源码](https://github.com/yangzixuan736-commits/esp32-p11-smart-home/blob/main/P11_Home/P11_Home.ino) · [构建配置](https://github.com/yangzixuan736-commits/esp32-p11-smart-home/blob/main/P11_Home/platformio.ini)

**验证**　文档记录了编译检查，三路联动和定时关断仍待实测。

## `02 /` Engineering Practice

- **零负载还是断线？** PC Monitor 把 `PC,0,50` 识别为有效读数。像 `PC,101,50` 这样的越界报文和过长的输入都不会刷新时间戳。超过 4.5 秒没有有效报文，网页下次轮询时用横线替代旧值。
- **追逐灯怎样循环？** Ambient Light 用 `(now / 230) % 5` 选择最亮的灯珠。每 230 毫秒前进一步，走完五颗灯珠正好 1.15 秒。
- **定时器启动失败怎么办？** Smart Home 先启动一次性定时器，成功后才接通辅助输出。切换场景时，程序先断开辅助输出，再更新灯和风扇。
- **怎样核对安装包？** 铁程的[版本校验模块](https://github.com/yangzixuan736-commits/tiecheng-rail-atlas/blob/main/app/src/main/java/cn/tiecheng/atlas/Release13.java)计算所选 APK 的 SHA-256，并对照已安装应用的包名和签名。

## `03 /` Currently Learning

- **项目中已使用**　ESP32、Arduino C++、Python 串口通信、JavaScript 和 Android WebView。
- **下一步学习**　计划从 STM32 外设控制和 ROS 2 节点通信入手。
- **长期关注**　计算机视觉与具身智能，尤其是机器人如何根据视觉信息调整动作。

## `04 /` Project Index

[ESP32 项目总目录](https://github.com/yangzixuan736-commits/esp32-projects) · 24 个独立工程，按实验主题查找。

<details>
<summary>传感与记录 · 5 项</summary>

- [`P02` 室温计](https://github.com/yangzixuan736-commits/esp32-p02-thermometer) · DS18B20 测温与高温提醒
- [`P07` Wi-Fi 信号表](https://github.com/yangzixuan736-commits/esp32-p07-wifi-signal) · 显示 RSSI 与五次采样均值
- [`P14` 三天天气站](https://github.com/yangzixuan736-commits/esp32-p14-weather-station) · 查询 Open-Meteo 预报
- [`P17` 颗粒物监测仪](https://github.com/yangzixuan736-commits/esp32-p17-air-monitor) · 读取 PMS5003 并校验数据帧
- [`P24` 温度记录仪](https://github.com/yangzixuan736-commits/esp32-p24-temperature-logger) · 每分钟向存储卡追加 CSV 记录

</details>

<details>
<summary>灯光与控制 · 6 项</summary>

- [`P01` 五灯氛围灯](https://github.com/yangzixuan736-commits/esp32-p01-ambient-light) · 网页调色与灯效切换
- [`P04` 自动风扇](https://github.com/yangzixuan736-commits/esp32-p04-auto-fan) · 双阈值启停与调速
- [`P11` 智能家居](https://github.com/yangzixuan736-commits/esp32-p11-smart-home) · 低压灯光与风扇联动
- [`P15` 自动浇水站](https://github.com/yangzixuan736-commits/esp32-p15-irrigation) · 土壤湿度与水位联动
- [`P16` 遥控小车](https://github.com/yangzixuan736-commits/esp32-p16-rover) · 双轮差速与指令超时停车
- [`P23` 红外遥控灯](https://github.com/yangzixuan736-commits/esp32-p23-ir-lamp) · 学习 NEC 按键并控制五灯

</details>

<details>
<summary>通信与数据传输 · 6 项</summary>

- [`P06` 蓝牙遥控器](https://github.com/yangzixuan736-commits/esp32-p06-ble-remote) · BLE 翻页与音乐控制
- [`P08` 电脑监视器](https://github.com/yangzixuan736-commits/esp32-p08-pc-monitor) · 串口采样与网页仪表盘
- [`P12` Wi-Fi 中继](https://github.com/yangzixuan736-commits/esp32-p12-wifi-router) · 通过 NAPT 转发流量
- [`P13` 按键语音助手](https://github.com/yangzixuan736-commits/esp32-p13-voice-assistant) · 录音回放与电脑端对话
- [`P19` 无线文件盘](https://github.com/yangzixuan736-commits/esp32-p19-sd-drive) · 通过网页读写 microSD 共享目录
- [`P20` 4G 随身热点](https://github.com/yangzixuan736-commits/esp32-p20-lte-hotspot) · SIM7600 拨号与 Wi-Fi 共享

</details>

<details>
<summary>桌面工具与交互 · 7 项</summary>

- [`P03` 联网时钟](https://github.com/yangzixuan736-commits/esp32-p03-ntp-clock) · NTP 校时与整点报时
- [`P05` 双人反应赛](https://github.com/yangzixuan736-commits/esp32-p05-reaction-duel) · 计时与抢跑判定
- [`P09` 四键小钢琴](https://github.com/yangzixuan736-commits/esp32-p09-mini-piano) · 按键演奏与旋律回放
- [`P10` 番茄工作钟](https://github.com/yangzixuan736-commits/esp32-p10-pomodoro) · 专注与休息交替计时
- [`P18` 电子宠物](https://github.com/yangzixuan736-commits/esp32-p18-pixel-pet) · 按键互动与 OLED 像素动画
- [`P21` 桌面助手](https://github.com/yangzixuan736-commits/esp32-p21-desk-assistant) · 闹钟、温控与彩灯联动
- [`P22` 手机面板](https://github.com/yangzixuan736-commits/esp32-p22-phone-panel) · 用旧手机控制设备并查看温度曲线

</details>
