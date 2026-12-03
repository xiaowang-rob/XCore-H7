# XCore V1.0 · STM32H743VIH6 引脚分配

阶段 3，2026-12-02。以立创 EDA 中已有的 U1 STM32H743VIH6 及 U3～U9 外围芯片为分配基准。下表覆盖全部 100 球位，按封装顶视图分行，跳过 I 行。球位和 AF 参考 ST DS12110 图 6、表 9 和表 10～14，外设行为参考 RM0433。当前文件是接线输入，EDA 工程中未写入新网络。

## 已放器件与资源分配

TX 和 RX 均以 STM32 为参照。表中未附 STM32 球号的信号直接以 GPIO 名查下方球位表。

| 功能 | 已放器件 / 板端 | STM32 实例与主要信号 |
|---|---|---|
| CAN FD 1 | U4 TCAN1042VDRBRQ1 | FDCAN1，TX PD1/E8、RX PD0/D8、STB PE11/H6 |
| CAN FD 2 | U5 TCAN1042VDRBRQ1 | FDCAN2，TX PB6/B5、RX PB5/C5、STB PA8/D9 |
| RS485 1 | U6 THVD1450DRBR | USART2，TX PD5/B6、RX PD6/C6、DE PD4/D7 |
| RS485 2 | U7 THVD1450DRBR | USART3，TX PD8/K9、RX PD9/J9、DE PD12/K10 |
| 外部 TTL 1 | 3.3 V 接口 | USART6，TX PC6/F10、RX PC7/E10 |
| 外部 TTL 2 | 3.3 V 接口 | UART7，TX PE8/J5、RX PE7/H5 |
| 独立调试串口 | 3.3 V 接口 | UART8，TX PE1/C4、RX PE0/D4 |
| BLE | U3 CC2340R52N0RGER | USART1，TX PB14/H10、RX PB15/G10；PE15/H7 可控复位 |
| Ethernet | U8 LAN8742Ai-CZ-TR | ETH AF11，RMII 九线含 MDC/MDIO，另 PE14/G7 控制 PHY 复位 |
| USB FS | Type-C | OTG_FS AF10，DM PA11/C10、DP PA12/B10，PA9/C9 作外部 VBUS 检测输入 |
| IMU 与外部 SPI | U9 BMI088，及外部扩展 | SPI1 AF5，SCK PB3/A7、MISO PB4/A6、MOSI PD7/D6；IMU 双 CS/双中断另列 |
| I²C 与电源监测 | U13 建议 INA238AIDGSR，及外部扩展 | I2C1 AF4，SCL PB8/B4、SDA PB9/A4；监测器轮询，ALERT 可留测试点 |
| MicroSD | 可选装配 | SDMMC1 AF12，1-bit 使用 PC8/F9、PC12/C8、PD2/B7 |
| 两线 SWD | STM32 独立调试 | SWDIO PA13/A10、SWCLK PA14/A9、NRST E1、GND、VTref |

六路串行资源为 USART1、USART2、USART3、USART6、UART7、UART8，彼此独立。两路 RS485 各占一个 USART 实例，由对应硬件 DE 控制各自收发器。使用公共时钟或共享存储资源的外设仍需在固件中完成资源配置。

## TFBGA100 球位

| 球位 | 芯片引脚 | 板级功能 | 模式及说明 |
|---|---|---|---|
| A1 | PC14 | LSE OSC32_IN | NC |
| A2 | PC13 | BMI088 陀螺数据就绪，接 U9 INT3 | GPIO 输入，EXTI13 |
| A3 | PE2 | 配置拨码 1 | GPIO 输入，默认上拉 |
| A4 | PB9 | I2C1_SDA | AF4，开漏 |
| A5 | PB7 | 扩展 GPIO1 | GPIO，候选 EXTI7 |
| A6 | PB4 | SPI1_MISO，共用总线 | AF5，完整 JTAG 禁用 |
| A7 | PB3 | SPI1_SCK，共用总线 | AF5，SWO 禁用 |
| A8 | PA15 | 外部 SPI_CS1 | GPIO 输出，上拉 |
| A9 | PA14 | SWCLK | AF0 |
| A10 | PA13 | SWDIO | AF0 |
| B1 | PC15 | LSE OSC32_OUT | NC |
| B2 | VBAT | 3V3_D | 无电池，随 VDD |
| B3 | PE3 | BMI088 加速度数据就绪，接 U9 INT1 | GPIO 输入，EXTI3 |
| B4 | PB8 | I2C1_SCL | AF4，开漏 |
| B5 | PB6 | FDCAN2_TX | AF9 |
| B6 | PD5 | USART2_TX，RS485-1 | AF7 |
| B7 | PD2 | 扩展 GPIO11 或 SDMMC1_CMD | 默认 GPIO，装卡 AF12 |
| B8 | PC11 | 扩展 GPIO9 或 SDMMC1_D3 | 默认 GPIO，4-bit 卡 AF12 |
| B9 | PC10 | 扩展 GPIO8 或 SDMMC1_D2 | 默认 GPIO，4-bit 卡 AF12 |
| B10 | PA12 | OTG_FS_DP | AF10 |
| C1 | PH0 | HSE OSC_IN | 专用振荡器 |
| C2 | VSS | GND | 逐球接地 |
| C3 | PE4 | BMI088 CSB1，加速度计 | GPIO 输出，上拉 |
| C4 | PE1 | UART8_TX，调试 | AF8 |
| C5 | PB5 | FDCAN2_RX | AF9 |
| C6 | PD6 | USART2_RX，RS485-1 | AF7 |
| C7 | PD3 | 外部 SPI_CS2 | GPIO 输出，上拉 |
| C8 | PC12 | 扩展 GPIO10 或 SDMMC1_CK | 默认 GPIO，装卡 AF12 |
| C9 | PA9 | USB VBUS 存在检测 | GPIO 输入，外部检测，见接口定义 |
| C10 | PA11 | OTG_FS_DM | AF10 |
| D1 | PH1 | HSE OSC_OUT | 专用振荡器 |
| D2 | VDD | 3V3_D | 逐球 100 nF |
| D3 | PE5 | BMI088 CSB2，陀螺仪 | GPIO 输出，上拉 |
| D4 | PE0 | UART8_RX，调试 | AF8 |
| D5 | BOOT0 | BOOT 选择 | 默认下拉，预留拉高入口 |
| D6 | PD7 | SPI1_MOSI，共用总线 | AF5 |
| D7 | PD4 | USART2_DE，RS485-1 | AF7，下拉 |
| D8 | PD0 | FDCAN1_RX | AF9 |
| D9 | PA8 | CAN2_STB | GPIO 输出，通过 VIO 上拉 |
| D10 | PA10 | 扩展 GPIO12 / 可选用户按键 | GPIO，按键与外部端口用互斥选路 |
| E1 | NRST | 系统复位，SWD 复位 | 专用，复位按键和测试点 |
| E2 | PC2_C | ADC3_INP0 保留 | 专用模拟球；本版默认不接 |
| E3 | PE6 | 配置拨码 2 | GPIO 输入，默认上拉 |
| E4 | VSS | GND | 逐球接地 |
| E5 | VSS | GND | 逐球接地 |
| E6 | VSS | GND | 逐球接地 |
| E7 | VCAP | VCORE | 两球相连，每球 2.2 µF 低 ESR |
| E8 | PD1 | FDCAN1_TX | AF9 |
| E9 | PC9 | 扩展 GPIO7 或 SDMMC1_D1 | 默认 GPIO，4-bit 卡 AF12 |
| E10 | PC7 | USART6_RX，外部 UART1 | AF7 |
| F1 | PC0 | VIN_MON，ADC1_INP10 | 分压候选，本轮未装并标开路，母线读数由 INA238 提供 |
| F2 | PC1 | ETH_MDC | AF11 |
| F3 | PC3_C | 扩展 ADC3_INP1 | 模拟直连 |
| F4 | VDDLDO | 3V3_D | 就近 4.7 µF |
| F5 | VDD | 3V3_D | 逐球 100 nF |
| F6 | VDD33USB | 3V3_D | 就近 1 µF + 100 nF，USB 内置稳压器关闭 |
| F7 | PDR_ON | 3V3_D | 启用内部 POR/PDR |
| F8 | VCAP | VCORE | 两球相连，每球 2.2 µF 低 ESR |
| F9 | PC8 | 扩展 GPIO6 或 SDMMC1_D0 | 默认 GPIO，装卡 AF12 |
| F10 | PC6 | USART6_TX，外部 UART1 | AF7 |
| G1 | VSSA | GND | 模拟回流就近接完整地 |
| G2 | PA0 | 扩展 ADC1_INP16 | 模拟 |
| G3 | PA4 | 扩展 ADC1_INP18 | 模拟 |
| G4 | PC4 | ETH_RMII_RXD0 | AF11 |
| G5 | PB2 | 错误状态 LED | GPIO 输出 |
| G6 | PE10 | 外部 SPI_CS3 | GPIO 输出，上拉 |
| G7 | PE14 | ETH_PHY_NRST | GPIO 推挽，外部下拉保持复位 |
| G8 | PD15 | 扩展 GPIO4 / TIM4_CH4 | GPIO 或 AF2 |
| G9 | PD11 | 外部 SPI_INT2 | GPIO 输入，EXTI11 |
| G10 | PB15 | USART1_RX，接 U3 BLE_UART_TX | AF4 |
| H1 | VDDA | 3V3_A | 内部连 VREF+，VREFBUF 关闭 |
| H2 | PA1 | ETH_RMII_REF_CLK | AF11 |
| H3 | PA5 | 扩展 ADC1_INP19 | 模拟 |
| H4 | PC5 | ETH_RMII_RXD1 | AF11 |
| H5 | PE7 | UART7_RX，外部 UART2 | AF7 |
| H6 | PE11 | CAN1_STB | GPIO 输出，通过 VIO 上拉 |
| H7 | PE15 | BLE_NRST 控制，接 U3 复位电路 | GPIO，经缓冲，独立 SWD 时可隔离 |
| H8 | PD14 | 扩展 GPIO3 / TIM4_CH3 | GPIO 或 AF2 |
| H9 | PD10 | 外部 SPI_INT1 | GPIO 输入，EXTI10 |
| H10 | PB14 | USART1_TX，接 U3 BLE_UART_RX | AF4 |
| J1 | VSS | GND | 逐球接地 |
| J2 | PA2 | ETH_MDIO | AF11 |
| J3 | PA6 | 扩展 ADC1_INP3 | 模拟 |
| J4 | PB0 | 扩展 ADC1_INP9 | 模拟 |
| J5 | PE8 | UART7_TX，外部 UART2 | AF7 |
| J6 | PE12 | 外部 SPI_CS4 | GPIO 输出，上拉 |
| J7 | PB10 | 通信状态 LED | GPIO 输出 |
| J8 | PB13 | ETH_RMII_TXD1 | AF11 |
| J9 | PD9 | USART3_RX，RS485-2 | AF7 |
| J10 | PD13 | 扩展 GPIO2 / TIM4_CH2 | GPIO 或 AF2 |
| K1 | VDD | 3V3_D | 逐球 100 nF |
| K2 | PA3 | 扩展 ADC1_INP15 | 模拟 |
| K3 | PA7 | ETH_RMII_CRS_DV | AF11 |
| K4 | PB1 | 扩展 ADC1_INP5 | 模拟 |
| K5 | PE9 | 扩展 GPIO5 / TIM1_CH1 | GPIO 或 AF1，候选 EXTI9 |
| K6 | PE13 | 系统运行 LED | GPIO 输出 |
| K7 | PB11 | ETH_RMII_TX_EN | AF11 |
| K8 | PB12 | ETH_RMII_TXD0 | AF11 |
| K9 | PD8 | USART3_TX，RS485-2 | AF7 |
| K10 | PD12 | USART3_DE，RS485-2 | AF7，下拉 |

## 共用接口及装配限制

| 项目 | 接线与设计检查 |
|---|---|
| **SPI1 共用** | PB3、PB4、PD7 同时走 U9 和外部接口。按 Bosch 表 14 和图 8 接 U9 SCK（8 脚）、SDI（9 脚），SDO1（15 脚）与 SDO2（10 脚）共接 MISO，PS（7 脚）接地选择陀螺 SPI。软件通过 PE4 接 CSB1（14 脚）、PE5 接 CSB2（5 脚）分开访问。外部 CS1～4 用 PA15、PD3、PE10、PE12，外部 INT1/2 用 PD10、PD11。六个 CS 上电去选，外部从机未选时必须释放 MISO。外接线长、SPI 模式或长事务可能影响 IMU，接线时预留外部支路隔离/阻尼位，固件在 SPI 总线内序列化访问并优先处理 IMU。 |
| **U9 的双中断** | PE3 接 INT1（16 脚），用于加速度数据就绪。PC13 接 INT3（12 脚），用于陀螺数据就绪。按 Bosch Rev 1.9 §3、§6、§7 复核中断输出配置、加速度计上电进入 SPI 的时序和读操作 dummy byte。 |
| **I2C1 共用** | PB8/PB9 同挂监测器和扩展接口。初选监测器 7-bit 地址 0x40（A0/A1 接地），外接模块若冲突可改监测器地址；上拉以总线实测负载核算。U13 按 INA238 的母线监测方案保留位号和 I²C 接口，重新核查器件引脚及寄存器。STM32 的 SCL/SDA 分配沿用。 |
| **EXTI** | 固定使用 EXTI3（PE3）、EXTI13（PC13）、EXTI10（PD10）、EXTI11（PD11）。建议对外额外中断使用 PB7/EXTI7、PE9/EXTI9（PE9 作 PWM 时重新分配）。PD13 与 PC13、PA10 与 PD10、PC11 与 PD11 分别占同号线。 |
| **扩展 GPIO / PWM** | 默认 GPIO 12 路，包括 PB7、PD13/14/15、PE9、PC8/9/10/11/12、PD2、PA10。PE9 = TIM1_CH1，PD13/14/15 = TIM4_CH2/3/4，后三路共享周期。PE2、PE6 单独留给两位拨码。PA10 若装用户键则通过装配选路切离扩展口，GPIO 数减少 1。蜂鸣器默认省略。 |
| **扩展 ADC** | 8 路，包括 PA0、PA3、PA4、PA5、PA6、PB0、PB1 和 PC3_C。PC0/VIN_MON 单独计数，PC2_C 备用。PC3_C 使用 ADC3 的独立模拟输入，按 RM0433 核对模拟开关及采样。VDDA 内部连 VREF+，VREFBUF 保持关闭。 |
| **MicroSD** | 默认不装时有 12 路 GPIO。1-bit 切换 PC8/D0、PC12/CK、PD2/CMD 后还剩 9 路，另装用户键则剩 8 路。DAT1～3 在卡端按卡规范留上拉，装配选路须避免扩展端扰动已装卡的信号。若改为 4-bit，PC9/10/11 也占用，只剩 6 路 GPIO，低于目标。 |
| **USB 与调试** | PA11/PA12 给 USB，FDCAN1 改走 PD0/PD1。PB3 用于 SPI SCK，保留两线 SWD 并关闭 SWO 和完整 JTAG。PA9 外部 VBUS 检测网络需限制争用和掉电注入电流，按 ST AN4879 与 AN2606 复核。 |
| **Ethernet** | 保留 9 根 ETH AF11 信号。以 U8 的 50 MHz REFCLKO 驱动 PA1。PHY 的 LED 信号和磁件偏置来自 U8 侧，在跨板 Header 处理，未占 STM32 GPIO。PE14 复位线建议外部下拉保持。 |
| **BLE** | U3 的独立 SWD、复位和启动引导按 TI RGE 引脚及参考板接线。PE15 是 STM32 的可选控制；应支持 STM32 复位或 ROM DFU 时让 BLE UART 保持静默，并可隔离控制线以便独立烧录。 |
| **状态 LED** | POWER 直接用受控电源轨，RUN/ERR/COM 分别用 PE13/PB2/PB10。上拉下拉与驱动极性留给电路设计。 |

### 上电与启动检查

- HSE 保留 PH0/PH1，HSE 频率与晶体外围按实际料号和 AN2867 核验。原图 X3 为 24 MHz，需按所属电路判断；不用于 LAN8742Ai 的 25 MHz 晶体参考方案。PC14/PC15 保持空置。
- VDD 逐点去耦，VDDLDO、本地 3.3 V USB 域、PDR_ON、VBAT、VDDA/VSSA 及 VCAP 处理按 DS12110 和 AN4938 核对。BOOT0 默认下拉，NRST 保留按键和 SWD，具体阻容、容差、上电和掉电顺序在电源设计确认。
- AN2606 §60 的 ROM 探测会复用应用信号，包括 PB14/PB15 串口、PA9/PA10、PA7、PC10～12、PE11～14。首板验证 ROM DFU 时 BLE 与外接设备静默，必要时断开外接 PA10 输入；验证 PHY 复位、CAN 待机与 SPI 片选在探测阶段的电平。应用的 UART8 继续独立用于日志。
- 已放器件继续保有位号。面向 12～36 V 且可能共母线，U10 计划改为 TI TPS26630RGER，U13 计划改为 INA238AIDGSR。更换电源符号与测点不改变 MCU 球位。本阶段未改图。

## 依据

- [ST DS12110 Rev 11](https://www.st.com/resource/en/datasheet/stm32h743vi.pdf) 与 [本地 Rev 9](../datasheets/DS12110_Rev9_STM32H743VI.pdf) 的 TFBGA100 图 6、表 9、表 10～14。
- [ST RM0433](https://www.st.com/resource/en/reference_manual/rm0433-stm32h743-753-and-stm32h750-value-line-advanced-arm-based-32-bit-mcus-stmicroelectronics.pdf#page=1)、[AN4938](https://www.st.com/resource/en/application_note/an4938-getting-started-with-stm32h74xig-and-stm32h75xig-mcu-hardware-development-stmicroelectronics.pdf)、[AN2606](https://www.st.com/resource/en/application_note/an2606-stm32-microcontroller-system-memory-boot-mode-stmicroelectronics.pdf)。
- [Bosch BMI088 Rev 1.9](https://www.bosch-sensortec.com/media/boschsensortec/downloads/datasheets/bst-bmi088-ds001.pdf) 的引脚、电路与数字接口章节、[Shuttle Board 图纸](https://www.bosch-sensortec.com/media/boschsensortec/downloads/shuttle_board_flyer/application_board_3_1/bst-bmi088-sf000.pdf#page=2)。
- [阶段 2 外围芯片选型](03_外围芯片选型.md) 与 [厂商资料索引](../references/阶段1_官方资料核实.md)。
