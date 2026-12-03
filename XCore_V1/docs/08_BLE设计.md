# XCore V1.0 · BLE 裸芯片设计

沿用 U3 **CC2340R52N0RGER**、已放晶体 X1 和天线座 JP1 的位号。模块端运行独立 BLE GATT 固件，STM32 通过 USART1 交换数据。RF 元件按 TI 4 × 4 mm RGE 参考板核准。

```mermaid
flowchart TD
    H7["STM32 USART1"] <-->|"3.3 V TX/RX"| BLE["U3 CC2340R5"]
    BLE --> RF["RGE 参考 RF 网络"]
    RF --> JP["JP1 U.FL 与外接天线"]
    CLK["X1 48 MHz"] --> BLE
    PROBE["独立 SWD 和复位"] --> BLE
```

| U3 信号 | 连接定义 |
|---|---|
| UART0 RXD | RGE 5 脚 DIO12，AF/MUX 3，接 U1 PB14/H10（TX）。 |
| UART0 TXD | RGE 6 脚 DIO13，AF/MUX 3，接 U1 PB15/G10（RX）。双方 3.3 V，留可拆串联位，用于独立烧录及 ROM DFU 时隔离。UART 的端口映射在 SysConfig 固化。 |
| SWD | RGE 7 脚 DIO16/SWDIO、8 脚 DIO17/SWDCK、13 脚 RSTN，以及 VTref、GND 引出。独立 SWD 为主烧录路径。 |
| 复位 | U1 PE15 经开漏缓冲可控 U3 RSTN。设计为 U1 复位期间可保持 U3 静默，并留可断开控制的装配位，方便独立 SWD。按 TI 参考板核查 RSTN 上拉、释放边沿和 DIO 上电状态。 |
| 48 MHz | RGE X48P 21、X48N 22 接 X1。现有 X1 的库标签为 48 MHz、7 pF、40 Ω，标称值落在 TI §7.20.3.1 的 HFXT 条件内。复核晶体正式规格的公差、全温 ESR、驱动等级、老化、寄生和内部 CL 设置。 |
| 低频时钟 | RGE 14/15 脚可留 32.768 kHz 晶体及调谐位，默认装配待功耗目标和链路时钟误差预算。固件按实际振荡源启用，更新 BLE 时钟准确度参数。 |
| 电源 | VDDS 11/18/24 取 3.3 V 支路，就地放去耦。VDDD 16、VDDR 2/20、DCDC 17 按参考网络连接，不能接作外设供电。按 RGE 图检查 GND 23 和裸焊盘。 |
| RF | ANT 1 经过 RGE 参考 RF 网络接 JP1，走 50 Ω 短单端线并连续参考地。在板边留同轴插拔区，控制天线、外壳及线束间距。 |

JP1 当前为 Hirose U.FL-R-SMT-1(10)。优先保留其位号，原厂料及机械图无法核对时采用已查到的 (60) 订货版本，并复核焊盘、线束和剪带供货。TI [SWRR189](https://www.ti.com/lit/zip/SWRR189) 已定位，当前工作区无法下载该包。已接好 U3 的供电、48 MHz 晶体、UART、独立 SWD 和复位。L5 为 10 µH，VDDR 配 10 µF 与近端旁路，VDDD 配 1 µF。R49/R50 为可拆 UART 连接。PE15 用 BLE_HOLD 控制 Q3；默认上拉使 BLE 保持复位，主控拉低后释放，独立烧录时可移除 R53。低频晶体默认省略，固件按实际低频时钟配置。参考 [SWRS272F](https://www.ti.com/lit/ds/symlink/cc2340r5.pdf) 表 6-1、6-19 与 §7.20.3.1、[SWRA834A](https://www.ti.com/lit/an/swra834a/swra834a.pdf#page=4)。

固件通过自定义 GATT 写入和通知传输数据，串口协议留帧长、校验与流控策略。BLE 断开或队列满时，STM32 运动控制仍按独立任务周期运行。

RF π 型焊位 C65/R54/C66 全部默认不装，射频通路暂未闭合，0402 焊位按射频寄生和回流约束保留。未把 TI RKP 参考网络的数值作为 RGE 量产值。PCB 放行前读回 RGE 原图及 BOM，确定匹配拓扑和定值，并核对 U.FL 中心触点及封装方向。
