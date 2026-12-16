<h1>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg">
    <img src="./assets/banner-light.svg" width="100%" alt="木木_build">
  </picture>
</h1>

## `00 /` About

我是 **木木_build**，电子信息工程专业在校生。这里是我的个人工程实验室（Engineering Lab）。

我在做 ESP32 桌面装置和 Android 铁路地图应用，通过这些项目学习嵌入式系统与软件开发。长期关注机器人、计算机视觉和具身智能。

## `01 /` Selected Projects

### [铁程](https://github.com/yangzixuan736-commits/tiecheng-rail-atlas) · Android 铁路地图

在地图上查车站、比较换乘方案，把选好的行程保存为乘车卡。Android 端用 Java 和 WebView 加载本地页面，JavaScript 按 GTFS 计划时刻推演列车位置。**地图演示不提供实时列车定位或晚点信息。**

[应用源码](https://github.com/yangzixuan736-commits/tiecheng-rail-atlas/tree/main/app/src/main) · [构建说明](https://github.com/yangzixuan736-commits/tiecheng-rail-atlas/blob/main/README.md#构建安卓应用) · [v0.17 发布包](https://github.com/yangzixuan736-commits/tiecheng-rail-atlas/releases/tag/v0.17)

**发布与验证**　发布页提供 APK 和 SHA-256 校验文件。时刻回归脚本仍使用旧版样本，当前版本的测试结果和真机记录待补充。

### [ESP32 PC Monitor](https://github.com/yangzixuan736-commits/esp32-p08-pc-monitor)

用 Python 的 `psutil` 采集 CPU 和内存占用率，经 USB 串口逐行发送。ESP32 校验后，手机网页每秒从 `/data` 读取一组数值。

[采样脚本](https://github.com/yangzixuan736-commits/esp32-p08-pc-monitor/blob/main/P08_PCMonitor/monitor.py) · [固件源码](https://github.com/yangzixuan736-commits/esp32-p08-pc-monitor/blob/main/P08_PCMonitor/P08_PCMonitor.ino) · [网页面板](https://github.com/yangzixuan736-commits/esp32-p08-pc-monitor/blob/main/P08_PCMonitor/Dashboard.h)

**验证**　README 记录了编译检查。电脑、开发板与手机的联调实测待补充。

### [ESP32 Ambient Light](https://github.com/yangzixuan736-commits/esp32-p01-ambient-light)

手机连上 ESP32 热点后，可以在网页调色、调亮度。五颗 WS2812B 的常亮、呼吸和追逐效果由板端计算，关闭网页后灯效仍可继续。

[固件源码](https://github.com/yangzixuan736-commits/esp32-p01-ambient-light/blob/main/P01_Ambient/P01_Ambient.ino) · [控制页源码](https://github.com/yangzixuan736-commits/esp32-p01-ambient-light/blob/main/P01_Ambient/Page.h)

**验证**　README 记录了编译检查。网页动画仅供预览，灯带实测待补充。

### [ESP32 Smart Home](https://github.com/yangzixuan736-commits/esp32-p11-smart-home)

这个低压直流实验用“回家”“夜间”“离开”切换灯光和风扇档位。辅助输出只接演示 LED，由板端定时器在约 60 秒后关断。**禁止接入市电或家用电器。**

[固件源码](https://github.com/yangzixuan736-commits/esp32-p11-smart-home/blob/main/P11_Home/P11_Home.ino) · [构建配置](https://github.com/yangzixuan736-commits/esp32-p11-smart-home/blob/main/P11_Home/platformio.ini)

**验证**　README 记录了编译检查。三路联动和定时关断的实物验证待补充。

## `02 /` Engineering Practice

- **零负载还是断线？** PC Monitor 把 `PC,0,50` 识别为有效读数。越界或过长的报文不会刷新时间戳。超过 4.5 秒没有有效报文，网页下次轮询时用横线替代旧值。
- **追逐灯怎样循环？** Ambient Light 用 `(now / 230) % 5` 选择最亮的灯珠。每 230 毫秒前进一步，第五颗之后回到第一颗。
- **定时器启动失败怎么办？** Smart Home 先启动一次性定时器，成功后才接通辅助输出。切换场景时，程序先断开辅助输出，再更新灯和风扇。
- **怎样核对安装包？** 铁程的[版本校验模块](https://github.com/yangzixuan736-commits/tiecheng-rail-atlas/blob/main/app/src/main/java/cn/tiecheng/atlas/Release13.java)计算所选 APK 的 SHA-256，并对照已安装应用的包名和签名。

## `03 /` Currently Learning

- **项目中已使用**　ESP32、Arduino C++、Python 串口通信、JavaScript 和 Android WebView。
- **下一步学习**　用 STM32 练习外设控制，用 ROS 2 学习机器人节点间的消息传递。
- **长期关注**　计算机视觉与具身智能，尤其是机器人如何根据视觉信息调整动作。

## `04 /` Project Index

<details>
<summary>ESP32 实验索引 · P01–P15</summary>

**P01 – P05**

- [`P01` 五灯氛围灯](https://github.com/yangzixuan736-commits/esp32-p01-ambient-light) · 网页调色与灯效切换
- [`P02` 室温计](https://github.com/yangzixuan736-commits/esp32-p02-thermometer) · DS18B20 测温与高温提醒
- [`P03` 联网时钟](https://github.com/yangzixuan736-commits/esp32-p03-ntp-clock) · NTP 校时与整点报时
- [`P04` 自动风扇](https://github.com/yangzixuan736-commits/esp32-p04-auto-fan) · 双阈值启停与调速
- [`P05` 双人反应赛](https://github.com/yangzixuan736-commits/esp32-p05-reaction-duel) · 计时与抢跑判定

**P06 – P10**

- [`P06` 蓝牙遥控器](https://github.com/yangzixuan736-commits/esp32-p06-ble-remote) · BLE 翻页与音乐控制
- [`P07` Wi-Fi 信号表](https://github.com/yangzixuan736-commits/esp32-p07-wifi-signal) · 显示 RSSI 与五次采样均值
- [`P08` 电脑监视器](https://github.com/yangzixuan736-commits/esp32-p08-pc-monitor) · 串口采样与网页仪表盘
- [`P09` 四键小钢琴](https://github.com/yangzixuan736-commits/esp32-p09-mini-piano) · 按键演奏与旋律回放
- [`P10` 番茄工作钟](https://github.com/yangzixuan736-commits/esp32-p10-pomodoro) · 专注与休息交替计时

**P11 – P15**

- [`P11` 智能家居](https://github.com/yangzixuan736-commits/esp32-p11-smart-home) · 低压灯光与风扇联动
- [`P12` Wi-Fi 中继](https://github.com/yangzixuan736-commits/esp32-p12-wifi-router) · 通过 NAPT 转发流量
- [`P13` 按键语音助手](https://github.com/yangzixuan736-commits/esp32-p13-voice-assistant) · 录音回放与电脑端对话
- [`P14` 三天天气站](https://github.com/yangzixuan736-commits/esp32-p14-weather-station) · 查询 Open-Meteo 预报
- [`P15` 自动浇水站](https://github.com/yangzixuan736-commits/esp32-p15-irrigation) · 土壤湿度与水位联动

</details>
