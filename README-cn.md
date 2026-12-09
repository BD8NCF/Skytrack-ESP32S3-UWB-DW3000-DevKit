# Skytrack-ESP32S3-UWB-DW3000-DevKit

"Skytrack ESP32S3 UWB DW3000 DevKit" 使用 ESP32S3 作为主控MCU，使用 DW3000 作为 UWB 收发器，其目的是提供一个 UWB 快速开发平台。

![](./images/ESP32S3-UWB-DW3000-pcba.v1.1.png)

![](./images/ESP32S3-UWB-DW3000-pcba-powerbank-01.png)

基本上，它是差不多是 ESP32S3 DevKit + DWM3000 这样的组合。其实，如果你有 ESP32S3 DevKit和DWM3000模块，可以使用一块洞洞板把它们组合起来。实际上，我最初的开发板原型就是这么做的。

![](./images/esp32-s3-devkit-dw3000.png)

后来我需要更多的功能，所以就专门设计了PCB，增加了一些其他的功能，例如：
* ssd1315 oled
* 附加的 led 灯，如 RF RX/TX，Alive等
* 增加了一个 MOS 通过 PWM 控制 led 灯的亮度
* 增了一个按钮

![](./images/ESP32S3-UWB-DW3000-PCB-3D1.png)
![](./images/ESP32S3-UWB-DW3000-PCB-3D2.png)

## 引脚功能

## 引脚说明

## 软件说明




