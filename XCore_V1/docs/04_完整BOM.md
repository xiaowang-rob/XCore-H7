# XCore V1.0 · 主板初版 BOM

2026-12-02。主板输入基线为 **12～36 V DC**，36 V 是连续输入上限，常用 4S 或 6S 电池，按可能与电机共母线设计。已放件沿用 EDA 位号，对需要换型的两颗器件保留 U10/U13 位号。本表含主板已放件和原理图后续需补件，可用于采购核对。标为待定的封装、位号或型号须在原理图定案后补齐。Ethernet 转接板的磁件、RJ45、LED 与板端 BOM 延后。

## 已放 IC 和有明确料号的器件

| 位号 | 数量 | 用途 | 完整订货型号 / 厂商 | 封装 | 现状、替代及资料 |
|---|---:|---|---|---|---|
| U1 | 1 | 主控 | STM32H743VIH6 / ST | TFBGA100，8 × 8 mm | 已放 C964146，沿用。[ST DS12110](https://www.st.com/resource/en/datasheet/stm32h743vi.pdf) |
| U3 | 1 | BLE SoC | CC2340R52N0RGER / TI | RGE VQFN-24，4 × 4 mm | 已放 C29966649，沿用。[TI SWRS272](https://www.ti.com/lit/ds/symlink/cc2340r5.pdf) |
| U4、U5 | 2 | 双 CAN FD | TCAN1042VDRBRQ1 / TI | DRB SON-8，3 × 3 mm | 已放 C2652857，按 2 Mbit/s 数据段能力。5 Mbit/s 备选 TCAN1042GVDRBRQ1。[TI SLLSES9](https://www.ti.com/lit/ds/symlink/tcan1042v-q1.pdf) |
| U6、U7 | 2 | 双 RS485 | THVD1450DRBR / TI | DRB SON-8，3 × 3 mm | 已放 C1850226。THVD1450DRBT 为小卷带备选。[TI THVD14xx](https://www.ti.com/lit/ds/symlink/thvd1450.pdf) |
| U8 | 1 | RMII PHY | LAN8742Ai-CZ-TR / Microchip | CZ VQFN-24，4 × 4 mm | 已放 C621425，主板沿用。LAN8742Ai-CZ 是托盘版。[Microchip DS00001989A](https://www.microchip.com/content/dam/mchp/documents/OTH/ProductDocuments/DataSheets/DS_LAN8742_00001989A.pdf) |
| U9 | 1 | 六轴 IMU | BMI088 / Bosch Sensortec | LGA-16，3 × 4.5 mm | 已放 C194919，沿用。[Bosch Rev 1.9](https://www.bosch-sensortec.com/media/boschsensortec/downloads/datasheets/bst-bmi088-ds001.pdf) |
| U10 | 1 | eFuse | **TPS26630RGER / TI** | RGE VQFN-24，4 × 4 mm | **已在原理图替换为 TI 版 C1850276。** TPS26630RGET 为 TI 小卷带备选。60 V 工作上限须以输入瞬态验证。[TI SLVSE94](https://www.ti.com/lit/ds/symlink/tps2663.pdf) |
| U11 | 1 | 12～36 V 受保护输入转 5 V | LM76005RNPR / TI | RNP WQFN-30，6 × 4 mm | 已放 C2866241；PVIN 应力验证后沿用。更高压拓扑按电源设计评估。[TI SNVSBK5](https://www.ti.com/lit/ds/symlink/lm76005.pdf) |
| U12 | 1 | 5 V 转 3.3 V | TPS62130ARGTR / TI | RGT VQFN-16，3 × 3 mm | 已放 C337502；可调反馈保持。固定版 TPS62132RGTR 需重审外围。[TI SLVSAG7](https://www.ti.com/lit/ds/symlink/tps62130.pdf) |
| U13 | 1 | 母线测量 | **INA238AIDGSR / TI** | DGS VSSOP-10 | **已在原理图替换为 INA238AIDGSR，C2868250。** 0～85 V 母线测量，同一 I²C 分配。DGS 原厂针脚编号已对照，仍需验证 EDA 封装并更新驱动。[TI INA238](https://www.ti.com/lit/ds/symlink/ina238.pdf) |
| D1、D2 | 2 | CAN ESD | PESD2CANFD24V-TR / Nexperia | SOT23，TO-236AB | 沿用 C552486。原厂订货表确认 SOT23，库绑定焊盘同为 SOT-23，供应备注 SC-70 待库方更正。[原厂订货表](https://www.nexperia.com/chemical-content/PESD2CANFD24V-T.html)[原厂数据手册](https://assets.nexperia.com/documents/data-sheet/PESD2CANFD24V-T.pdf) |
| D3、D4 | 2 | RS485 ESD | SM712-02HTG / Littelfuse | SOT23-3 | 已放 C172881。按系统共模与钳位复核。[Littelfuse SM712](https://www.littelfuse.com/assetdocs/littelfuse-tvs-diode-array-sm712-datasheet?assetguid=8313a28c-8802-4d47-a2a7-e30b5b1f67d8) |
| JP1 | 1 | 2.4 GHz 外接天线座 | U.FL-R-SMT-1(10) / Hirose | SMT，50 Ω | 已放 C88373。若原厂图或供应无法复核，用 U.FL-R-SMT-1(60) 并按原厂图核对。[Hirose (60)](https://www.hirose.com/ja/product/p/CL0331-0472-2-60) |
| X1 | 1 | BLE 48 MHz 晶体 | SX20Y048000B71T014 / TKD | SMD2016-4P | 已放 C20623612，48 MHz、7 pF、40 Ω 标称。与 TI RGE 参考板、晶体全温规格交叉校验。[TI HFXT 规范](https://www.ti.com/lit/ds/symlink/cc2340r5.pdf) |
| X3 | 1 | STM32 HSE 候选 | XL7EL89CKI-111YLC-24M / YXC | SMD2016-4P | 已从 ETH 页移到 MCU 页，保留 C2965580 与 X3 位号。24 MHz、CL 8 pF，配 C18/C19。PHY 需另配 25 MHz。[立创 C2965580](https://www.lcsc.com/product-detail/C2965580.html) · [ST AN2867](https://www.st.com/resource/en/application_note/an2867-oscillator-design-guide-for-stm8afals-and-stm32-mcusmpus-stmicroelectronics.pdf) |
| SW1 | 1 | MCU 复位 | B3U-1000P / Omron | SMD，3 × 2.5 mm | C231329，按下将 MCU_NRST 接地。[Omron B3U](https://components.omron.com/us-en/products/switches/B3U) |
| C18、C19 | 2 | HSE 负载 | CC0603JRNPO9BN100 / Yageo | 0603 | C106245，10 pF / 50 V、NP0，首调按 ST AN2867 验证。[C106245](https://www.lcsc.com/product-detail/C106245.html) |
| C20、C21 | 2 | U11 入口去耦 | CNC6P1X7R2A475K250AE / TDK | 1210 | C5331025，4.7 µF / 100 V、X7R，按 36 V 与瞬态时的有效容量核对。[C5331025](https://www.lcsc.com/product-detail/C5331025.html) |
| C22–C25 | 4 | U11 5 V 输出电容组 | CL32A476KOJNNNE / Samsung | 1210 | C2932477，47 µF / 16 V、X5R，四颗标称 188 µF，按温度和偏压验证。[C2932477](https://www.lcsc.com/product-detail/C2932477.html) |
| C26 | 1 | U12 3.3 V 输出 | CL31B226KPHNNNE / Samsung | 1206 | C87996，22 µF / 10 V、X7R。[C87996](https://www.lcsc.com/product-detail/C87996.html) |
| C27 | 1 | U12 软启动 | CC0603KRX7R9BB332 / Yageo | 0603 | C107088，3.3 nF / 50 V、X7R。[C107088](https://www.lcsc.com/product-detail/C107088.html) |
| C28 | 1 | U12 AVIN 旁路 | CC0603KRX7R6BB104 / Yageo | 0603 | C519438，100 nF / 10 V、X7R。 |
| R7、R8 | 2 | I²C1 上拉 | 0603WAF4701T5E / UNI-ROYAL | 0603 | 保留原图 C23162，4.7 kΩ ±1%。R7 上拉 SCL，R8 上拉 SDA，以 100 kHz 起测。[采购](https://www.lcsc.com/product-detail/C23162.html) |
| R9 | 1 | UVLO/OVP 电阻梯上臂 | RC0805FR-07332KL / Yageo | 0805 | C137544，332 kΩ ±1%。[采购](https://www.lcsc.com/product-detail/C137544.html) |
| R10 | 1 | UVLO/OVP 电阻梯中臂 | RC0603FR-0730KL / Yageo | 0603 | C100001，30 kΩ ±1%。[采购](https://www.lcsc.com/product-detail/C100001.html) |
| R11 | 1 | UVLO/OVP 电阻梯下臂 | RC0603FR-0711K3L / Yageo | 0603 | C137803，11.3 kΩ ±1%。[采购](https://www.lcsc.com/product-detail/C137803.html) |
| R12 | 1 | eFuse 限流 | RC0603FR-079K1L / Yageo | 0603 | C114639，9.1 kΩ ±1%。[采购](https://www.lcsc.com/product-detail/C114639.html) |
| R13 | 1 | PGTH 接地配置 | RC0603JR-070RL / Yageo | 0603 | C95177，0 Ω。[采购](https://www.lcsc.com/product-detail/C95177.html) |
| C29–C31 | 3 | eFuse 三处去耦 | GRM31CR72A105KA01L / Murata | 1206 | C77097，1 µF / 100 V、X7R。[Murata](https://search.murata.co.jp/Ceramy/image/img/A01X/G101/ENG/GRM31CR72A105KA01-01.pdf) |
| C32 | 1 | eFuse 输出斜率 | CC0603KRX7R9BB223 / Yageo | 0603 | C106222，22 nF / 50 V、X7R。[采购](https://www.lcsc.com/product-detail/C106222.html) |
| TP1、TP2 | 2 | SHDN、MODE 测点 | 5015 / Keystone | SMD | C2906768，两脚位各用一个单端测点。[采购](https://www.lcsc.com/product-detail/C2906768.html) |
| C33、C37 | 2 | CAN 5 V 旁路 | CC0603KRX7R6BB104 / Yageo | 0603 | C519438，100 nF / 10 V、X7R。 |
| C35、C39 | 2 | CAN 3.3 V 旁路 | CC0603KRX7R9BB104 / Yageo | 0603 | C14663，100 nF / 50 V、X7R，沿用原图。 |
| C34、C36、C38、C40 | 4 | CAN 两路双电源储能 | CL10A475KP8NNNC / Samsung | 0603 | C1705，4.7 µF / 10 V、X5R，校核偏压后容量。[采购](https://www.lcsc.com/product-detail/C1705.html) |
| R14、R15 | 2 | CAN STB 上拉 | 0603WAF1002T5E / UNI-ROYAL | 0603 | C25804，10 kΩ，各自上拉到 3V3_D。[采购](https://www.lcsc.com/product-detail/C25804.html) |
| L3、L4 | 2 | CAN 共模电感 | ACT45B-510-2P-TL003 / TDK | 1812，4.5 × 3.2 mm | C76584，51 µH、200 mA。DNP 并保留焊盘。[原厂](https://www.tdk-electronics.tdk.com/inf/30/ds/act45b.pdf) |
| R16–R19 | 4 | CAN 共模电感旁路 | RC0603JR-070RL / Yageo | 0603 | C95177，0 Ω，默认装配。[采购](https://www.lcsc.com/product-detail/C95177.html) |
| R20、R21 | 2 | CAN 终端 | RC1206FR-07120RL / Yageo | 1206 | C114928，120 Ω ±1%。[采购](https://www.lcsc.com/product-detail/C114928.html) |
| SW2 | 1 | 两路 CAN 终端拨码 | 1825058-1 / TE Connectivity | 2 位 SPST，SMD 2.54 mm | C5168888，默认两位 OFF。[原厂](https://www.te.com/en/product-1825058-1.html) |
| C41、C42 | 2 | RS485 3.3 V 去耦 | CC0603KRX7R9BB104 / Yageo | 0603 | C14663，100 nF / 50 V，X7R。[采购](https://www.lcsc.com/product-detail/C14663.html) |
| R22、R23、R30、R31 | 4 | RS485 DE 下拉、RX 上拉 | 0603WAF1002T5E / UNI-ROYAL | 0603 | C25804，10 kΩ。[采购](https://www.lcsc.com/product-detail/C25804.html) |
| R24、R25 | 2 | RS485 终端 | RC1206FR-07120RL / Yageo | 1206 | C114928，120 Ω ±1%。[采购](https://www.lcsc.com/product-detail/C114928.html) |
| R26–R29 | 4 | RS485 A/B 外偏置 | RC0603FR-07330RL / Yageo | 0603 | C105881，330 Ω ±1%，默认不装，保留焊盘。[原厂](https://yageogroup.com/component-documentation/download/specsheet/RC0603FR-07330RL) |
| SW3 | 1 | RS485 终端拨码 | 1825058-1 / TE Connectivity | 2 位 SPST，SMD 2.54 mm | C5168888，默认两位 OFF。[原厂](https://www.te.com/en/product-1825058-1.html) |

## 主板待补件及定值条件

下表使用功能位号，正式位号随原理图分配。保险丝、电感、MLCC、分流器和连接器的料号随封装、容差和供货确认。

| 功能位号 / 部件 | 预计数量 | 初选或计算起点 | 定料条件和依据 |
|---|---:|---|---|
| Q_INPUT / Q_PULLDOWN | 各 1 | 已放 Q1 TI CSD19537Q3，DQG SON-8 / Q2 BSS138LT1G，SOT23 | 对照 [TI SLVUBI8A 图 11 与 BOM](https://www.ti.com/lit/ug/slvubi8a/slvubi8a.pdf)，按 VGS、SOA、故障关断和温升定案。 |
| F_VIN / D_VIN | 各 1 | F1、D10 已保留焊盘，默认不装 | SMBJ33A 移出。根据最高正常输入、脉冲波形、母线阻抗、钳位及线束额定选型号。[Littelfuse SMBJ](https://www.littelfuse.com/~/media/electronics/datasheets/tvs_diodes/littelfuse_tvs_diode_smbj_datasheet.pdf.pdf#page=1) |
| U10 储能与状态 | 1 组 | 样机设定已落图，储能及状态扩展待定 | 核对稳定性、热插拔、故障恢复和所需掉电保持时间。[TI TPS2663x](https://www.ti.com/lit/ds/symlink/tps2663.pdf) |
| R6 | 1 | WSL2512R0200FEA，C553969，20 mΩ，两端式，PCB 以独立 Kelvin 线取样 | 2.5 A 时 50 mV、0.125 W。按脉冲、限流及测量最小电流定封装、功率档。[TI INA238](https://www.ti.com/lit/ds/symlink/ina238.pdf) |
| U11 5 V Buck 外围 | 1 组 | 6.8 µH、C22–C25 标称 188 µF、100 kΩ / 24.9 kΩ FB，400 kHz | 36 V 档重校核压降、输入电容耐压与降额、峰值电流、热及环路。BOOT、BIAS、VCC、EN 等按原厂应用分配。[TI LM76005](https://www.ti.com/lit/ds/symlink/lm76005.pdf) |
| U12 3.3 V Buck 外围 | 1 组 | 2.2 µH、10 µF 输入、22 µF 输出、初画 R4/R5 316 kΩ / 100 kΩ FB（名义 3.328 V） | 按偏置后容量、稳压容差、启动与短路测试确认。[TI TPS62130A](https://www.ti.com/lit/ds/symlink/tps62130.pdf) |
| U1 去耦、晶振、复位与启动 | 1 组 | VCAP 每球 2.2 µF 低 ESR、三处 VDD 近端去耦、VDDLDO、USB 域和 VDDA 电容，RESET 按键及 BOOT0 偏置 | 球位见 [05_MCU引脚分配](05_MCU引脚分配.md)，数值、额定及 HSE CL 结合 [ST AN4938](https://www.st.com/resource/en/application_note/an4938-getting-started-with-stm32h74xig-and-stm32h75xig-mcu-hardware-development-stmicroelectronics.pdf) 定料。 |
| USB 端接 | 1 组 | 主板 D5 / U14 / R34–R38 已接线 | 主板保留信号网络，由项目方完成排针及外部 Type-C 连接。[ST USBLC6-2](https://www.st.com/resource/en/datasheet/usblc6-2.pdf) |
| U8 主板时钟与 MDI | 1 组 | 25 MHz 晶体、49.9 Ω / 1% ×4、12.1 kΩ / 1% ×1、供电和 strap 外围 | 主板器件已接线，X4 为 25 MHz 样机起点。转接板器件延后。[Microchip QFN Checklist](https://www.microchip.com/content/dam/mchp/documents/OTH/ProductDocuments/SupportingCollateral/LAN8742AQFNRevASchematicChecklist.pdf) |
| U3 RF / DC-DC / SWD | 1 组 | RF 网络、内部调压外围、可选 32.768 kHz、调试焊盘及拉阻 | 电源及数字部分已接线。RGE RF 部分仍需原包和匹配值核对。[TI SWRR189](https://www.ti.com/lit/zip/SWRR189) |
| U9 滤波、调试及偏置 | 1 组 | VDD/VDDIO 的近端 100 nF 各一、3.3 V 滤波、双 CS 偏置 | 已按 Bosch 图 8 接线，待样机核查板上噪声。[IMU 设计](09_IMU设计.md) |
| 用户与现场连接器 | 待分页 | 输入、双 CAN、双 RS485、TTL、SWD、I²C、SPI、GPIO/ADC、两位拨码、四颗 0603 LED | 对外接口由项目方统一选用排针及分配针序。临时 J2 已撤，电源入口留 VIN_RAW 和 GND。MicroSD 仅预留 1-bit 装配，默认不装。 |
| 可选扩展电源限流 | 2 路 | 5 V 和 3.3 V 扩展电源各一路 | 按扩展 0.50 A / 0.30 A 预算、短路隔离、掉电和反灌条件选型。 |

进采购前先定输入有保护上限及正负瞬态，复核 U10/U13 封装与 D1/D2 焊盘，并核对 BLE 参考设计。待电源和机械确认后再生成可下单版本。MCU 与 POWER 页已开始接线并保存，PCB 没有进入布局。
## 原理图审查时的全量 BOM 回读

以下记录当前图纸的实际装配状态。器件数据页链接对应库中标注的页面，关键规格及例外见 [设计检查清单](10_设计检查清单.md)。

| 位号 | 数量 | 订货型号 | 厂商 | 封装 | 值 / 耐压 | 默认装配 | 料号 |
|---|---:|---|---|---|---|---|---|
| C1、C2、C14 | 3 | CL10A225KO8NNNC | SAMSUNG(三星) | 0603 | 2.2uF / 16V | 装 | [C23630](https://item.szlcsc.com/datasheet/CL10A225KO8NNNC/24366.html) |
| C3、C4、C5、C9、C11、C12、C17、C35、C39、C41、C42 | 11 | CC0603KRX7R9BB104 | YAGEO(国巨) | 0603 | 100nF / 50V | 装 | [C14663](https://item.szlcsc.com/datasheet/CC0603KRX7R9BB104/15331.html) |
| C6、C7 | 2 | CL10A475KO8NNNC | SAMSUNG(三星) | 0603 | 4.7uF / 16V | 装 | [C19666](https://item.szlcsc.com/datasheet/CL10A475KO8NNNC/20375.html) |
| C8、C10、C15 | 3 | CL10A105KB8NNNC | SAMSUNG(三星) | 0603 | 1uF / 50V | 装 | [C15849](https://item.szlcsc.com/datasheet/CL10A105KB8NNNC/16531.html) |
| C13 | 1 | CC0603KRX7R8BB474 | — | 0603 | 470nF | 装 | C106854 |
| C16 | 1 | CL31A106KBHNNNE | SAMSUNG(三星) | 1206 | 10uF / 50V | 装 | [C13585](https://item.szlcsc.com/datasheet/CL31A106KBHNNNE/14236.html) |
| C18、C19 | 2 | CC0603JRNPO9BN100 | YAGEO(国巨) | 0603 | 10pF / 50V | 装 | [C106245](https://item.szlcsc.com/datasheet/CC0603JRNPO9BN100/107460.html) |
| C20、C21 | 2 | CNC6P1X7R2A475K250AE | TDK | 1210 | 4.7uF / 100V | 装 | [C5331025](https://item.szlcsc.com/datasheet/CNC6P1X7R2A475K250AE/6090294.html) |
| C22、C23、C24、C25 | 4 | CL32A476KOJNNNE | SAMSUNG(三星) | 1210 | 47uF / 16V | 装 | [C2932477](https://item.szlcsc.com/datasheet/CL32A476KOJNNNE/3277790.html) |
| C26 | 1 | CL31B226KPHNNNE | SAMSUNG(三星) | 1206 | 22uF / 10V | 装 | [C87996](https://item.szlcsc.com/datasheet/CL31B226KPHNNNE/89174.html) |
| C27 | 1 | CC0603KRX7R9BB332 | YAGEO(国巨) | 0603 | 3.3nF / 50V | 装 | [C107088](https://item.szlcsc.com/datasheet/CC0603KRX7R9BB332/108304.html) |
| C28、C33、C37、C43、C44、C46、C47、C52、C53、C54、C56、C57、C58、C61、C62、C64 | 16 | CC0603KRX7R6BB104 | YAGEO(国巨) | 0603 | 100nF / 10V | 装 | [C519438](https://item.szlcsc.com/datasheet/CC0603KRX7R6BB104/536109.html) |
| C29、C30、C31 | 3 | GRM31CR72A105KA01L | muRata(村田) | 1206 | 1uF / 100V | 装 | [C77097](https://item.szlcsc.com/datasheet/GRM31CR72A105KA01L/78224.html) |
| C32 | 1 | CC0603KRX7R9BB223 | YAGEO(国巨) | 0603 | 22nF / 50V | 装 | [C106222](https://item.szlcsc.com/datasheet/CC0603KRX7R9BB223/107437.html) |
| C34、C36、C38、C40、C45、C55 | 6 | CL10A475KP8NNNC | SAMSUNG(三星) | 0603 | 4.7uF / 10V | 装 | [C1705](https://item.szlcsc.com/datasheet/CL10A475KP8NNNC/2057.html) |
| C48、C49 | 2 | CC0603JRNPO9BN150 | YAGEO(国巨) | 0603 | 15pF / 50V | 装 | [C107037](https://item.szlcsc.com/datasheet/CC0603JRNPO9BN150/108253.html) |
| C50 | 1 | CC0603JRNPO9BN471 | YAGEO(国巨) | 0603 | 470pF | 装 | [C106211](https://atta.szlcsc.com/upload/public/pdf/source/20170505/1493957838062.pdf) |
| C51、C63 | 2 | CC0603KRX7R7BB105 | YAGEO(国巨) | 0603 | 1uF / 16V | 装 | [C106248](https://item.szlcsc.com/datasheet/CC0603KRX7R7BB105/107463.html) |
| C59、C60 | 2 | CL10A106KP8NNNC | SAMSUNG(三星) | 0603 | 10uF / 10V | 装 | [C19702](https://item.szlcsc.com/datasheet/CL10A106KP8NNNC/20411.html) |
| C65、C66 | 2 | GRM1555C1H1R5CA01D | muRata(村田) | 0402 | 1.5pF / 50V | DNP | [C76958](https://item.szlcsc.com/datasheet/GRM1555C1H1R5CA01D/78085.html) |
| C67、C68、C69、C70、C71、C72、C73、C74 | 8 | CC0603KRX7R7BB102 | YAGEO(国巨) | 0603 | 1nF / 16V | 装 | [C519403](https://item.szlcsc.com/datasheet/CC0603KRX7R7BB102/536074.html) |
| D1、D2 | 2 | PESD2CANFD24V-TR | Nexperia(安世) | SOT23 | — | 装 | [C552486](https://item.szlcsc.com/datasheet/PESD2CANFD24V-TR/573483.html) |
| D3、D4 | 2 | SM712-02HTG | Littelfuse(美国力特) | SOT-23 | — | 装 | [C172881](https://item.szlcsc.com/datasheet/SM712-02HTG/184270.html) |
| D5 | 1 | USBLC6-2SC6 | ST(意法半导体) | SOT-23-6L | — | 装 | [C7519](https://item.szlcsc.com/datasheet/USBLC6-2SC6/7996.html) |
| D6、D7 | 2 | LTST-C190KGKT | LITEON(光宝) | 0603 | — | 装 | [C125094](https://item.szlcsc.com/datasheet/LTST-C190KGKT/136370.html) |
| D8 | 1 | LTST-C190KRKT | LITEON(光宝) | 0603 | — | 装 | [C94869](https://item.szlcsc.com/datasheet/LTST-C190KRKT/96069.html) |
| D9 | 1 | LTST-C190TBKT-5A | LITEON(光宝) | 0603 | — | 装 | [C284902](https://item.szlcsc.com/datasheet/LTST-C190TBKT-5A/270299.html) |
| D10 | 1 | SMCJ36CA | Littelfuse(美国力特) | DO-214AB | — | DNP | [C151283](https://item.szlcsc.com/datasheet/SMCJ36CA/162623.html) |
| D11、D12、D13 | 3 | TPD4E05U06DQAR | TI(德州仪器) | USON-10(1x2.5) | — | 装 | [C138714](https://www.ti.com/cn/lit/ds/symlink/tpd4e05u06.pdf) |
| F1 | 1 | 0451002.MRL | Littelfuse(美国力特) | 2410 | — | DNP | [C99547](https://item.szlcsc.com/datasheet/0451002.MRL/100761.html) |
| FB1 | 1 | GZ2012D101TF | Sunlord(顺络) | 0805 | — | 装 | [C1015](https://item.szlcsc.com/datasheet/GZ2012D101TF/1367.html) |
| FB2、FB3、FB4 | 3 | BLM18PG221SN1D | muRata(村田) | 0603 | — | 装 | [C80165](https://item.szlcsc.com/datasheet/BLM18PG221SN1D/81310.html) |
| J1 | 1 | B-2100S05P-A110 | Ckmtw(灿科盟) | 插件,P=2.54mm | — | 装 | [C124379](https://item.szlcsc.com/datasheet/B-2100S05P-A110/125654.html) |
| JP1 | 1 | U.FL-R-SMT-1(10) | HRS(广濑) | SMD | 6GHz | 装 | [C88373](https://item.szlcsc.com/datasheet/U.FL-R-SMT-1(10)/89552.html) |
| L1 | 1 | XAL6060-682MEC | Coilcraft(线艺) | SMD,6.4x6.1mm | 6.8uH | 装 | [C5355913](https://www.coilcraft.com/getmedia/ea51f14b-7f32-4dc6-8dfe-d4b70549040f/xal60xx.pdf) |
| L2 | 1 | XFL4020-222MEB | Coilcraft(线艺) | SMD,4x4mm | 2.2uH | 装 | [C5361188](https://www.coilcraft.com/getmedia/50632d43-da1b-4cdb-8ab4-3029cab51df3/xfl4020.pdf) |
| L3、L4 | 2 | ACT45B-510-2P-TL003 | TDK | SMD,4.5x3.2mm | — | DNP | [C76584](https://item.szlcsc.com/datasheet/ACT45B-510-2P-TL003/77711.html) |
| L5 | 1 | MLZ2012N100LT000 | TDK | 0805 | 10uH | 装 | [C88182](https://item.szlcsc.com/datasheet/MLZ2012N100LT000/89360.html) |
| Q1 | 1 | CSD19537Q3 | TI(德州仪器) | VSON-8-EP(3.3x3.3) | — | 装 | [C478469](https://www.ti.com/cn/lit/ds/symlink/csd19537q3.pdf) |
| Q2、Q3 | 2 | BSS138LT1G | onsemi(安森美) | SOT-23 | — | 装 | [C82045](https://item.szlcsc.com/datasheet/BSS138LT1G/83200.html) |
| R1、R14、R15、R22、R23、R30、R31、R32、R33、R36、R45、R46、R47、R48、R63、R64、R65、R66、R71、R72 | 20 | 0603WAF1002T5E | UNI-ROYAL(厚声) | 0603 | 10kΩ | 装 | [C25804](https://item.szlcsc.com/datasheet/0603WAF1002T5E/26547.html) |
| R2、R5 | 2 | 0603WAF1003T5E | UNI-ROYAL(厚声) | 0603 | 100kΩ | 装 | [C25803](https://item.szlcsc.com/datasheet/0603WAF1003T5E/26546.html) |
| R3 | 1 | 0603WAF2492T5E | UNI-ROYAL(厚声) | 0603 | 24.9kΩ | 装 | [C25962](https://item.szlcsc.com/datasheet/0603WAF2492T5E/26705.html) |
| R4 | 1 | 0603WAF3163T5E | UNI-ROYAL(厚声) | 0603 | 316kΩ | 装 | [C25814](https://item.szlcsc.com/datasheet/0603WAF3163T5E/26557.html) |
| R6 | 1 | WSL2512R0200FEA | VISHAY(威世) | 2512 | 20mΩ | 装 | [C553969](https://item.szlcsc.com/datasheet/WSL2512R0200FEA/575042.html) |
| R7、R8 | 2 | 0603WAF4701T5E | UNI-ROYAL(厚声) | 0603 | 4.7kΩ | 装 | [C23162](https://item.szlcsc.com/datasheet/0603WAF4701T5E/23889.html) |
| R9 | 1 | RC0805FR-07332KL | YAGEO(国巨) | 0805 | 332kΩ | 装 | [C137544](https://item.szlcsc.com/datasheet/RC0805FR-07332KL/148860.html) |
| R10 | 1 | RC0603FR-0730KL | YAGEO(国巨) | 0603 | 30kΩ | 装 | [C100001](https://item.szlcsc.com/datasheet/RC0603FR-0730KL/101215.html) |
| R11 | 1 | RC0603FR-0711K3L | YAGEO(国巨) | 0603 | 11.3kΩ | 装 | [C137803](https://atta.szlcsc.com/upload/public/pdf/source/20180224/C181757_15194369480721363983.pdf) |
| R12 | 1 | RC0603FR-079K1L | YAGEO(国巨) | 0603 | 9.1kΩ | 装 | [C114639](https://item.szlcsc.com/datasheet/RC0603FR-079K1L/115883.html) |
| R13、R16、R17、R18、R19、R49、R50、R53 | 8 | RC0603JR-070RL | YAGEO(国巨) | 0603 | 0Ω | 装 | [C95177](https://item.szlcsc.com/datasheet/RC0603JR-070RL/96378.html) |
| R20、R21、R24、R25 | 4 | RC1206FR-07120RL | YAGEO(国巨) | 1206 | 120Ω | 装 | [C114928](https://atta.szlcsc.com/upload/public/pdf/source/20180821/C275644_0D56F95EFF785E7D9A1FEF436B37DA78.pdf) |
| R26、R27、R28、R29 | 4 | RC0603FR-07330RL | YAGEO(国巨) | 0603 | 330Ω | DNP | [C105881](https://atta.szlcsc.com/upload/public/pdf/source/20180821/C275644_0D56F95EFF785E7D9A1FEF436B37DA78.pdf) |
| R34、R35 | 2 | RC0603FR-075K1L | YAGEO(国巨) | 0603 | 5.1kΩ | 装 | [C105580](https://item.szlcsc.com/datasheet/RC0603FR-075K1L/106795.html) |
| R37、R51、R52 | 3 | RC0603FR-07100KL | YAGEO(国巨) | 0603 | 100kΩ | 装 | [C14675](https://item.szlcsc.com/datasheet/RC0603FR-07100KL/15343.html) |
| R38、R55、R56、R57、R58、R59、R60、R61、R62、R67、R68、R69、R70 | 13 | 0603WAF1001T5E | UNI-ROYAL(厚声) | 0603 | 1kΩ | 装 | [C21190](https://item.szlcsc.com/datasheet/0603WAF1001T5E/21904.html) |
| R39、R40、R41、R42 | 4 | RC0603FR-0749R9L | YAGEO(国巨) | 0603 | 49.9Ω | 装 | [C114625](https://atta.szlcsc.com/upload/public/pdf/source/20180821/C275644_0D56F95EFF785E7D9A1FEF436B37DA78.pdf) |
| R43 | 1 | RC0603FR-0712K1L | YAGEO(国巨) | 0603 | 12.1kΩ | 装 | [C123417](https://atta.szlcsc.com/upload/public/pdf/source/20180821/C275644_0D56F95EFF785E7D9A1FEF436B37DA78.pdf) |
| R44 | 1 | 0603WAF1501T5E | UNI-ROYAL(厚声) | 0603 | 1.5kΩ | 装 | [C22843](https://item.szlcsc.com/datasheet/0603WAF1501T5E/23570.html) |
| R54 | 1 | 0402WGF0000TCE | UNI-ROYAL(厚声) | 0402 | 0Ω | DNP | [C17168](https://item.szlcsc.com/datasheet/0402WGF0000TCE/17853.html) |
| R73、R74、R75、R76 | 4 | 0603WAF220JT5E | UNI-ROYAL(厚声) | 0603 | 22Ω | 装 | [C23345](https://atta.szlcsc.com/upload/public/pdf/source/20200306/C422600_1E6D84923E4A46A82E41ADD87F860B5C.pdf) |
| SW1 | 1 | B3U-1000P | OMRON(欧姆龙) | SMD,2.5x3mm | 12V | 装 | [C231329](https://item.szlcsc.com/datasheet/B3U-1000P/231216.html) |
| SW2、SW3、SW4 | 3 | 1825058-1 | TE Connectivity(泰科电子) | SMD | 24V | 装 | [C5168888](https://item.szlcsc.com/datasheet/1825058-1/5817865.html) |
| TP1、TP2 | 2 | 5015 | Keystone | TEST-SMD_L2.7-W1.0 | — | 装 | [C2906768](https://item.szlcsc.com/datasheet/5015/3179846.html) |
| U1 | 1 | STM32H743VIH6 | ST(意法半导体) | TFBGA-100 | — | 装 | [C964146](https://item.szlcsc.com/datasheet/STM32H743VIH6/1048938.html) |
| U3 | 1 | CC2340R52N0RGER | TI(德州仪器) | VQFN-24(4x4) | — | 装 | [C29966649](https://www.ti.com.cn/cn/lit/ds/symlink/cc2340r2.pdf) |
| U4、U5 | 2 | TCAN1042VDRBRQ1 | TI(德州仪器) | HVSON-8-EP(3x3) | — | 装 | [C2652857](https://www.ti.com/cn/lit/ds/symlink/tcan1042v-q1.pdf) |
| U6、U7 | 2 | THVD1450DRBR | TI(德州仪器) | VSON-8(3x3) | — | 装 | [C1850226](https://www.ti.com/cn/lit/ds/symlink/thvd1452.pdf) |
| U8 | 1 | LAN8742AI-CZ-TR | MICROCHIP(美国微芯) | VQFN-24-EP(4x4) | — | 装 | [C621425](https://item.szlcsc.com/datasheet/LAN8742AI-CZ-TR/651430.html) |
| U9 | 1 | BMI088 | Bosch(博世) | LGA-16(3x4.5) | — | 装 | [C194919](https://item.szlcsc.com/datasheet/BMI088/239391.html) |
| U10 | 1 | TPS26630RGER | TI(德州仪器) | VQFN-24(4x4) | 4.5V~60V | 装 | [C1850276](https://www.ti.com/cn/lit/ds/symlink/tps2663.pdf) |
| U11 | 1 | LM76005RNPR | TI(德州仪器) | WQFN-30-EP(4x6) | — | 装 | [C2866241](https://www.ti.com/cn/lit/ds/symlink/lm76005.pdf) |
| U12 | 1 | TPS62130ARGTR | TI(德州仪器) | QFN-16-EP(3x3) | — | 装 | [C337502](https://www.ti.com/cn/lit/ds/symlink/tps62132.pdf) |
| U13 | 1 | INA238AIDGSR | TI(德州仪器) | VSSOP-10-0.5mm | — | 装 | [C2868250](https://www.ti.com/cn/lit/ds/symlink/ina238.pdf) |
| U14 | 1 | SN74LVC1G17DBVR | TI(德州仪器) | SOT-23-5 | — | 装 | [C7836](https://www.ti.com/cn/lit/ds/symlink/sn74lvc1g17.pdf) |
| X1 | 1 | SX20Y048000B71T014 | TKD(泰晶) | SMD2016-4P | 48MHz | 装 | [C20623612](https://item.szlcsc.com/datasheet/SX20Y048000B71T014/22021318.html) |
| X3 | 1 | XL7EL89CKI-111YLC-24M | YXC(扬兴晶振) | SMD2016-4P | 24MHz | 装 | [C2965580](https://item.szlcsc.com/datasheet/XL7EL89CKI-111YLC-24M/3357716.html) |
| X4 | 1 | 7M25000013 | TXC(晶技) | SMD3225-4P | 25MHz | 装 | [C331585](https://item.szlcsc.com/datasheet/7M25000013/310610.html) |
