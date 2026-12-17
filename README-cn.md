# Skytrack-ESP32S3-UWB-DW3000-DevKit

[English](./README.md)

"Skytrack ESP32S3 UWB DW3000 DevKit" 使用 ESP32S3 作为主控MCU，使用 DW3000 作为 UWB 收发器，其目的是提供一个 UWB 快速开发平台。

![](./images/ESP32S3-UWB-DW3000-pcba.v1.1.png)

![](./images/ESP32S3-UWB-DW3000-pcba-powerbank-01.png)

基本上，它差不多是 ESP32S3 DevKit + DWM3000 这样的组合。其实，如果你有 ESP32S3 DevKit和DWM3000模块，可以使用一块洞洞板把它们组合起来。实际上，我最初的开发板原型就是这么做的。

![](./images/esp32-s3-devkit-dw3000.png)

后来我需要更多的功能，所以就专门设计了PCB，增加了一些其他的功能，例如：
* ssd1315 oled
* 附加的 led 灯，如 RF RX/TX，Alive等
* 增加了一个 MOS 管，用 PWM 控制 LED 亮度
* 增加了一个按钮

![](./images/ESP32S3-UWB-DW3000-PCB-3D1.png)
![](./images/ESP32S3-UWB-DW3000-PCB-3D2.png)

## 引脚功能

| IO# | 组件 | 用途 | 说明 |
|-----|------|------|------|
| 0 |  | Boot |  |
| 1 | DW3000 | DW3000-RESET |  |
| 2 | DW3000 | DW3000-WAKEUP |  |
| 3 |  |  |  |
| 4 |  |  |  |
| 5 |  | STATE_LED_ON | LED 亮度控制，PWM |
| 6 |  | ALIVE LED |  |
| 7 |  |  |  |
| 8 |  |  |  |
| 9 | OLED | OLED-SDA | I2C OLED |
| 10 | OLED | OLED-SCL | I2C OLED |
| 11 |  |  |  |
| 12 |  |  |  |
| 13 |  |  |  |
| 14 |  |  |  |
| 15 |  |  |  |
| 16 |  |  |  |
| 17 |  |  |  |
| 18 |  | UART1-RX | 可复用 |
| 19 | USB | USB D- | USB |
| 20 | USB | USB D+ | USB |
| 21 |  |  |  |
| 26 | Flash |  | 模组内 Flash，未引出 |
| 27 | Flash |  | 模组内 Flash，未引出 |
| 28 | Flash |  | 模组内 Flash，未引出 |
| 29 | Flash |  | 模组内 Flash，未引出 |
| 30 | Flash |  | 模组内 Flash，未引出 |
| 31 | Flash |  | 模组内 Flash，未引出 |
| 32 | Flash |  | 模组内 Flash，未引出 |
| 33 | PSRAM |  | Octal SPI PSRAM |
| 34 | PSRAM |  | Octal SPI PSRAM |
| 35 | PSRAM |  | Octal SPI PSRAM |
| 36 | PSRAM |  | Octal SPI PSRAM |
| 37 | PSRAM |  | Octal SPI PSRAM |
| 38 | DW3000 | DW3000-MOSI | SPI2 |
| 39 | DW3000 | DW3000-MISO | SPI2 |
| 40 | DW3000 | DW3000-CLK | SPI2 |
| 41 | DW3000 | DW3000-CS | SPI2 |
| 42 | DW3000 | DW3000-IRQ |  |
| 43 |  | UART0-TX | GPIO 与 UART0 可复用 |
| 44 |  | UART0-RX | GPIO 与 UART0 可复用 |
| 45 |  | SW1 | 按钮 |
| 46 |  |  |  |
| 47 |  |  |  |
| 48 | WS2812B | WS2812B-RMT | RGB_CTL |

说明:
板上的 LED: RF RX/TX，是直接从 DW3000 引出，由 DW3000 控制其亮/灭，不由 ESP32S3 的 IO 来控制。

## 软件说明

### ESP IDF
`esp-idf/Drivers` 目录下是 Qorvo 官方提供的驱动，主要是针对 nRF52840-DK 和 STM Nucleo F429 开发板，不能直接用于 ESP32 系列。我们提供这个驱动的目的，是供你在开发过程中作为参考。

`esp-idf/ESP32UWB-Example` 目录下适配本开发板的 DW3000 例子程序。这些程序是基于 Qorvo 官方的例程，使用 br101 的 ESP32 DW3000 驱动，经过适当的修改。

你可以在已经安装好 ESP-IDF 的开发环境 (如 VSCode) 打开，编译，然后刷写到开发板。

### Arduino
`arduino/libraries` 目录下有两个 Arduino 的库：`Dw3000` 和 `ssd1306`。

把这两个库目录复制到你自己电脑上的 Arduino 库目录中。通常是在 `C:\Users\<your name>\Documents\Arduino\libraries`。你就可以在你的 Arduino 程序中调用这两个库提供的功能。

因为 ssd1315 差不多可以说是 ssd1306 的升级版，代码完全兼容，所以我们把板上的 ssd1315 当作 ssd1306 来使用。`ssd1306` 库的作者是 Alexey Dynda, 因为原程序中的引脚定义与本开发板不同，我仅仅只是修改了其中的引脚定义，让程序可以正常运行。你可以打开这个 `ssd1306` 目录下的 `examples/demos/ssd1306_demo/ssd1306_demo.ino`，编译并上传固件，就可以在开发板的 OLED 显示屏上看到演示。

`Dw3000` 库的作者是 Yannick SILVA，因为原程序中的引脚定义与本开发板不同，我仅仅只是修改了其中的引脚定义。你可以打开 `Dw3000` 目录下的 `examples/ex_00a_reading_dev_id/ex_00a_reading_dev_id.ino`，编译并上传固件，就可以使用串口工具看到串口输出 DW3000 芯片的 Id。

`Dw3000` 下的其他例子程序我没有逐一测试，理论上应该都可以正常运行。

## 购买

你可以从淘宝购买这个开发板: https://item.taobao.com/item.htm?id=1062690007188
