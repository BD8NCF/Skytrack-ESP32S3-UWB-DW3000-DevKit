# Skytrack-ESP32S3-UWB-DW3000-DevKit

[中文](./README-cn.md)

The Skytrack ESP32-S3 UWB DW3000 DevKit uses an ESP32-S3 as the main MCU and a DW3000 as the UWB transceiver. It is a platform for getting UWB development started quickly.

![](./images/ESP32S3-UWB-DW3000-pcba.v1.1.png)

![](./images/ESP32S3-UWB-DW3000-pcba-powerbank-01.png)

It is essentially an ESP32-S3 DevKit plus a DWM3000. If you already have an ESP32-S3 DevKit and a DWM3000 module, you can wire them together on a protoboard. That is how the first prototype of this board was built.

![](./images/esp32-s3-devkit-dw3000.png)

More features were needed later, so a dedicated PCB was designed. The additions include:

* an SSD1315 OLED
* extra LEDs, such as RF RX/TX and Alive
* a MOSFET that sets LED brightness with PWM
* a button

![](./images/ESP32S3-UWB-DW3000-PCB-3D1.png)
![](./images/ESP32S3-UWB-DW3000-PCB-3D2.png)

## Pin functions

| IO# | Component | Function | Notes |
|-----|-----------|----------|-------|
| 0 |  | Boot |  |
| 1 | DW3000 | DW3000-RESET |  |
| 2 | DW3000 | DW3000-WAKEUP |  |
| 3 |  |  |  |
| 4 |  |  |  |
| 5 |  | STATE_LED_ON | LED brightness, PWM |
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
| 18 |  | UART1-RX | Also usable as GPIO |
| 19 | USB | USB D- | USB |
| 20 | USB | USB D+ | USB |
| 21 |  |  |  |
| 26 | Flash |  | Flash inside the module, not broken out |
| 27 | Flash |  | Flash inside the module, not broken out |
| 28 | Flash |  | Flash inside the module, not broken out |
| 29 | Flash |  | Flash inside the module, not broken out |
| 30 | Flash |  | Flash inside the module, not broken out |
| 31 | Flash |  | Flash inside the module, not broken out |
| 32 | Flash |  | Flash inside the module, not broken out |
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
| 43 |  | UART0-TX | GPIO and UART0 share this pin |
| 44 |  | UART0-RX | GPIO and UART0 share this pin |
| 45 |  | SW1 | Button |
| 46 |  |  |  |
| 47 |  |  |  |
| 48 | WS2812B | WS2812B-RMT | RGB_CTL |

Note:

The RF RX/TX LEDs on the board are wired directly to the DW3000 and are turned on and off by the DW3000. They are not controlled by ESP32-S3 GPIOs.

## Software

### ESP-IDF

`esp-idf/Drivers` contains the official Qorvo driver. It targets the nRF52840-DK and the STM Nucleo F429, and cannot be used directly on the ESP32 family. It is included here as a reference while you develop.

`esp-idf/ESP32UWB-Example` contains DW3000 examples adapted for this board. They are based on Qorvo's official examples and br101's ESP32 DW3000 driver, with the changes needed for this hardware.

Open the project in an environment where ESP-IDF is already installed (for example VS Code), build it, and flash it to the board.

### Arduino

`arduino/libraries` contains two Arduino libraries: `Dw3000` and `ssd1306`.

Copy both library folders into the Arduino libraries directory on your computer, usually `C:\Users\<your name>\Documents\Arduino\libraries`. You can then call them from your own Arduino sketches.

The onboard display is an SSD1315. An SSD1315 is essentially a newer SSD1306, and the code is fully compatible, so the board uses it as an SSD1306. The `ssd1306` library is by Alexey Dynda. The original pin definitions do not match this board, so only those pins were changed to make the sketch run. Open `examples/demos/ssd1306_demo/ssd1306_demo.ino` in the `ssd1306` directory, compile it, and upload it. The demo appears on the board's OLED.

The `Dw3000` library is by Yannick SILVA. Only the pin definitions were changed, because the original pins do not match this board. Open `examples/ex_00a_reading_dev_id/ex_00a_reading_dev_id.ino` in the `Dw3000` directory, compile it, and upload it. A serial terminal then prints the DW3000 chip ID.

The other examples under `Dw3000` have not been tested one by one. In principle they should run as well.

## Buy

You can buy this board on Taobao: https://item.taobao.com/item.htm?id=1062690007188
