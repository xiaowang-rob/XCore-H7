# MCU 引脚分配

STM32H743VIH6 为 8 × 8 mm、0.8 mm 间距的 TFBGA100，2 MB Flash，订货温度等级 −40～85 °C。下表覆盖全部 100 个球位，按数据手册顶视图排列，I 行跳过。球位以 DS12110 Rev 9 图 6 和表 9 为本地基准，并与 Rev 11 图 6 交叉检查。复用查 Rev 9 表 10～14；PA9 的 OTG_FS_VBUS 在表 9 的附加功能列。82 GPIO 为器件资源计数，包含 PC14/15 和 PC2_C/PC3_C 等受限引脚；PH0/PH1 在本方案用于 HSE。参见 [ST 资料索引](../references/资料索引.md)。

| 球位 | 芯片引脚 | 板级功能 | 模式及说明 |
|---|---|---|---|
| A1 | PC14 | LSE OSC32_IN | NC |
| A2 | PC13 | IMU INT2 | GPIO 输入，EXTI13 |
| A3 | PE2 | SPI4_SCK，IMU | AF5 |
| A4 | PB9 | I2C1_SDA | AF4，开漏 |
| A5 | PB7 | 扩展 GPIO1 | GPIO，候选 EXTI7 |
| A6 | PB4 | SPI1_MISO | AF5，完整 JTAG 禁用 |
| A7 | PB3 | SPI1_SCK | AF5，SWO 禁用 |
| A8 | PA15 | 外部 SPI_CS1 | GPIO 输出，上拉 |
| A9 | PA14 | SWCLK | AF0 |
| A10 | PA13 | SWDIO | AF0 |
| B1 | PC15 | LSE OSC32_OUT | NC |
| B2 | VBAT | 3V3_D | 无电池，随 VDD |
| B3 | PE3 | IMU INT1 数据就绪 | GPIO 输入，EXTI3 |
| B4 | PB8 | I2C1_SCL | AF4，开漏 |
| B5 | PB6 | FDCAN2_TX | AF9 |
| B6 | PD5 | USART2_TX，RS485-1 | AF7 |
| B7 | PD2 | 扩展 GPIO11 或 SDMMC1_CMD | 默认 GPIO，装卡 AF12 |
| B8 | PC11 | 扩展 GPIO9 或 SDMMC1_D3 | 默认 GPIO，4-bit 卡 AF12 |
| B9 | PC10 | 扩展 GPIO8 或 SDMMC1_D2 | 默认 GPIO，4-bit 卡 AF12 |
| B10 | PA12 | OTG_FS_DP | AF10 |
| C1 | PH0 | HSE OSC_IN | 专用振荡器 |
| C2 | VSS | GND | 逐球接地 |
| C3 | PE4 | IMU_CS | GPIO 输出，上拉 |
| C4 | PE1 | UART8_TX，调试 | AF8 |
| C5 | PB5 | FDCAN2_RX | AF9 |
| C6 | PD6 | USART2_RX，RS485-1 | AF7 |
| C7 | PD3 | 外部 SPI_CS2 | GPIO 输出，上拉 |
| C8 | PC12 | 扩展 GPIO10 或 SDMMC1_CK | 默认 GPIO，装卡 AF12 |
| C9 | PA9 | USB VBUS 存在检测 | GPIO 输入，外部检测，见接口定义 |
| C10 | PA11 | OTG_FS_DM | AF10 |
| D1 | PH1 | HSE OSC_OUT | 专用振荡器 |
| D2 | VDD | 3V3_D | 逐球 100 nF |
| D3 | PE5 | SPI4_MISO，IMU | AF5 |
| D4 | PE0 | UART8_RX，调试 | AF8 |
| D5 | BOOT0 | BOOT 选择 | 默认下拉，预留拉高入口 |
| D6 | PD7 | SPI1_MOSI | AF5 |
| D7 | PD4 | USART2_DE，RS485-1 | AF7，下拉 |
| D8 | PD0 | FDCAN1_RX | AF9 |
| D9 | PA8 | CAN2_STB | GPIO 输出，通过 VIO 上拉 |
| D10 | PA10 | ESP_BOOT，开漏下拉驱动 | GPIO 输出 |
| E1 | NRST | 系统复位，SWD 复位 | 专用，复位按键和测试点 |
| E2 | PC2_C | 可选输入电流监测 ADC3_INP0 | 模拟直连，默认预留 |
| E3 | PE6 | SPI4_MOSI，IMU | AF5 |
| E4 | VSS | GND | 逐球接地 |
| E5 | VSS | GND | 逐球接地 |
| E6 | VSS | GND | 逐球接地 |
| E7 | VCAP | VCORE | 两球相连，每球 2.2 µF 低 ESR |
| E8 | PD1 | FDCAN1_TX | AF9 |
| E9 | PC9 | 扩展 GPIO7 或 SDMMC1_D1 | 默认 GPIO，4-bit 卡 AF12 |
| E10 | PC7 | USART6_RX，外部 UART1 | AF7 |
| F1 | PC0 | VIN_MON，ADC1_INP10 | 模拟，保护后母线分压 |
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
| G10 | PB15 | USART1_RX，接 ESP_UART1_TX | AF4 |
| H1 | VDDA | 3V3_A | 内部连 VREF+，VREFBUF 关闭 |
| H2 | PA1 | ETH_RMII_REF_CLK | AF11 |
| H3 | PA5 | 扩展 ADC1_INP19 | 模拟 |
| H4 | PC5 | ETH_RMII_RXD1 | AF11 |
| H5 | PE7 | UART7_RX，外部 UART2 | AF7 |
| H6 | PE11 | CAN1_STB | GPIO 输出，通过 VIO 上拉 |
| H7 | PE15 | ESP_EN 释放控制 | GPIO 输出，缓冲输入默认下拉 |
| H8 | PD14 | 扩展 GPIO3 / TIM4_CH3 | GPIO 或 AF2 |
| H9 | PD10 | 外部 SPI_INT1 | GPIO 输入，EXTI10 |
| H10 | PB14 | USART1_TX，接 ESP_UART1_RX | AF4 |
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

## 并行使用与装配选项

| 项目 | 结论 |
|---|---|
| 核心资源 | ETH、OTG_FS、FDCAN1/2、USART1/2/3/6、UART7/8、SPI1/4、I2C1 绑定到不同实例，同一装配版本无重复物理球位。UART8 为独立日志口。 |
| USB 与 CAN | PA11/PA12 给 USB，FDCAN1 换到 PD0/PD1；FDCAN2 用 PB5/PB6。 |
| FDCAN2、I2C、SPI | PB5/PB6 占用常见 SPI1_MOSI 和 I2C1_SCL 选项；改用 PD7 和 PB8。SPI1_MISO 选 PB4，SPI1_SCK 选 PB3，保留两线 SWD。 |
| RMII 与 UART | PA2、PB10/11、PC6/7 等串口备选需要避让。USART2/3 采用 PD 组，USART1 采用 PB14/PB15。 |
| EXTI | 固定中断是 PE3/EXTI3、PD10/EXTI10、PD11/EXTI11、PC13/EXTI13；推荐 GPIO 外部中断用 PB7/EXTI7、PE9/EXTI9。EXTI 同号线只能选一个端口；例如 PD13 和 PC13 不可同时作 EXTI13。GPIO 担任 PWM 时不承诺同脚的独立中断。 |
| 扩展 PWM | PE9 TIM1_CH1；PD13/14/15 为 TIM4_CH2/3/4，后 3 路共享同一个定时器周期。 |
| 扩展 ADC | 8 路，七路 ADC1 与一路 ADC3；VIN_MON 独立占 ADC1_INP10，PC2_C 可给电流监测。PC2_C/PC3_C 使用各自 ADC3 专用模拟通道，按 RM0433 配置模拟开关；量程受 VDDA、前端及裕量限制。 |
| 默认或 1-bit 卡 | 默认 GPIO 11 路。装 1-bit SDMMC1 时通过互斥的 0 Ω 路由转移 PC8/PC12/PD2，仍有 8 路扩展 GPIO。卡端 DAT1～3 按卡规范独立上拉，卡检测省略，以初始化/轮询判断。 |
| 4-bit 卡 | PC9/10/11 额外切给卡，只剩 5 路外部 GPIO；本版排除这一装配规格。若要 4-bit 卡和 8 路以上原生 GPIO 并存，可转为 STM32H743ZIT6（LQFP144）并重做全部引脚、电源和 PCB 评估，或以 I2C GPIO 扩展器补低速 I/O。 |
| USB HS | 外置 ULPI 使用与 RMII、扩展 ADC、无线等重叠的典型球位，V1.0 不预留 ULPI。PB14/PB15 的 OTG_HS 内置 FS PHY 也与 USART1 重叠。本方案只布 PA11/PA12 的 USB FS。 |
| 可选用户功能 | 默认不装按键、蜂鸣器或地址拨码。若需要，按键可用扩展 GPIO，地址拨码可用 I2C GPIO 扩展；CAN/RS485 终端跳帽无需 MCU 引脚。 |

进入 ROM System Memory 后，AN2606 规定的探测复用会覆盖应用配置。需检查 PA9、PA7、PA2、PB14/15、PC10～12 以及 PE11～14 等 ROM 探测球位的外部上下拉、外设驱动及误触发，特别验证 PHY 复位默认低和 CAN STB 默认高的有效性。调试口 UART8 为应用日志口，ROM DFU 和 SWD 另行验证。
