# 无间 Nu1L · DS4 8K Lite

适用于 DS4 Lite 单 IMU 主板，底面带 SW5 拨码。采用 CH32V307VCT6 和 Tokmas C54308212，支持 8 kHz USB 回报。

## 下载

- [完整包](https://github.com/purezmt/Nu1L-DS4-8K-Lite/releases/download/v0.2.33/Nu1L-DS4-8K-Lite.zip)
- [Windows x64 安装版](https://github.com/purezmt/Nu1L-DS4-8K-Lite/releases/download/v0.2.33/Nu1L-v0.2.33-Setup.exe) · [便携版](https://github.com/purezmt/Nu1L-DS4-8K-Lite/releases/download/v0.2.33/Nu1L-v0.2.33-Portable.exe)
- [DS4 v0.2.33 签名更新包](配置器/DS4-v0.2.33.nu1l) · [快速使用说明](快速使用说明.txt)

配置器 v0.2.33 内置 DS4 Lite v0.2.33 固件，支持首次烧录。已有旧版固件的手柄可在「固件管理」中导入签名更新包，按提示备份四个配置槽。

左右摇杆可独立调节速度自适应滤波，默认值为 50。摇杆页的负 RC 使用体感同款二维前馈，腰射和开镜可分别启用。体感页保留独立的速度自适应滤波。

[固件与配置器源码](https://github.com/purezmt/Nu1L-DS4-8K-Lite/releases/download/v0.2.33/Nu1L-DS4-v0.2.33-src.zip) · [SHA256 校验值](https://github.com/purezmt/Nu1L-DS4-8K-Lite/releases/download/v0.2.33/SHA256SUMS.txt)

## PCB

| 文件 | 用途 |
| --- | --- |
| [主板 Gerber](PCB/打板/DS4-Lite-主板-Gerber.zip) | DS4 Lite 单 IMU 主板 |
| [Type-C Gerber](PCB/打板/Type-C-小板-Gerber.zip) | USB 接口小板 |
| [嘉立创 EDA 专业版工程](PCB/嘉立创EDA专业版/GyroForge8K-Lite.eprj2) · [导入文件](PCB/嘉立创EDA专业版/GyroForge8K-Lite.epro2) | 原理图和 PCB 编辑 |

两块板分别打板，选 4 层、1.2 mm、JLC04121H-7628 叠层和阻抗控制。工程中的主板请选择带 U101 的 `main board v0.2.0`。

硬件基于 [P1nkDog DS4 v0.2.0](https://github.com/P1nkDog/8khz-ds4-gamepad-ch32v307/tree/v0.2.0)，主板增加 IMU 及配套电路，Type-C 小板沿用原版。硬件采用 [CERN-OHL-S-2.0](PCB/LICENSE)。
