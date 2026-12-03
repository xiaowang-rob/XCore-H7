# XCore-H7 V1.0 · MCU 与 POWER 接线表

输入定义为 12～36 V DC 连续，常用 4S / 6S，按可能与电机共母线处理。用于在现有立创工程逐项接线和回读。器件新位号随现有原理图分配。

## MCU 页

| U1 球位 / 信号 | 网络或连接 | 首轮装配 |
|---|---|---|
| D2、F5、K1 VDD | 3V3_D | 每球近端 100 nF，加近端 4.7 µF。 |
| F4 VDDLDO | 3V3_D | 近端 4.7 µF。 |
| E7、F8 VCAP | VCORE | 两球互连，各自就地 2.2 µF 低 ESR 到 GND；该网仅归内部稳压器。 |
| F6 VDD33USB | 3V3_D | 近端 1 µF + 100 nF，按直接供电设置固件。 |
| B2 VBAT、F7 PDR_ON | 3V3_D | VBAT 随 VDD，不外接电池。PDR_ON 启用内部电源监控。 |
| C2、E4、E5、E6、J1 VSS | GND | 所有球与完整地平面相连。 |
| H1 VDDA、G1 VSSA | 3V3_A、GND | 3V3_D 经滤波到 VDDA，近端 1 µF + 100 nF。VREF+ 在此封装内与 VDDA 并联，VREFBUF 禁用。 |
| E1 NRST | MCU_NRST | 接复位按键到 GND、近端 100 nF、SWD 复位脚。上拉按 ST 复位和调试要求核对。 |
| D5 BOOT0 | MCU_BOOT0 | 候选 10 kΩ 默认下拉，测试焊盘或跳帽临时拉高。按启动选项字节和 ROM DFU 验证。 |
| A10 PA13、A9 PA14 | SWDIO、SWCLK | 同端引出 VTref=3V3_D、GND、MCU_NRST。SWO 不引出。 |
| C1 PH0、D1 PH1 | HSE_IN、HSE_OUT | X3 为 24 MHz，1/3 脚接 HSE_IN/HSE_OUT，2/4 脚接 GND。C18/C19 各 10 pF 到 GND，按晶体 CL 8 pF 和约 3 pF 等效寄生起算，按 ST AN2867 验证起振裕量。 |
| A1 PC14、B1 PC15 | LSE 备用球位 | 默认悬空。 |
| C4 PE1、D4 PE0 | DEBUG_TX、DEBUG_RX | 3.3 V UART8 AF8。TX/RX 网络已留，统一安排排针时接入 GND。 |

完整球位和用途见 [阶段 3 MCU 引脚分配](../../docs/05_MCU引脚分配.md)。MCU 电源和复位参考 [DS12110](https://www.st.com/resource/en/datasheet/stm32h743vi.pdf)、[AN4938](https://www.st.com/resource/en/application_note/an4938-getting-started-with-stm32h74xig-and-stm32h75xig-mcu-hardware-development-stmicroelectronics.pdf)、[AN2867](https://www.st.com/resource/en/application_note/an2867-oscillator-design-guide-for-stm8afals-and-stm32-mcusmpus-stmicroelectronics.pdf)。

## POWER 页

网络顺序为 VIN_RAW → 支路保险丝 → VIN_FUSED → U10 输入保护 → EFUSE_OUT → 分流器 → VIN_PROT → U11 → 5V_SYS → U12 → 3V3_D。U13 用 Kelvin 线量分流器两端。VIN_RAW、VIN_FUSED、EFUSE_OUT、VIN_PROT、5V_SYS、3V3_D 各留测点及相邻 GND 测点。

### U10 换型与外围

保留 **U10** 位号。目标 **TI TPS26630RGER / LCSC C1850276**。已更换并回读厂商料号和引脚，Q1/Q2 已接。PCB 封装仍待和原厂图交叉检查。输入开关与信号 FET 拓扑按 TI 图 8-7 和 EVM 图 11 落图。

| TI U10 RGE 针脚 | 网络或处理 |
|---|---|
| 1、2 IN | VIN_FUSED，外部功率 NMOS 漏极同节点。 |
| 3 B_GATE、4 DRV、5 IN_SYS | 3 接功率 NMOS 栅极和快速下拉 NMOS 漏极。4 接快速下拉 NMOS 栅极。5 接两颗外部 NMOS 源极。 |
| 6 UVLO、7 OVP | EFUSE_IN_SYS → R9 332 kΩ → EFUSE_UVLO → R10 30 kΩ → EFUSE_OVP → R11 11.3 kΩ → GND。采用 TI §9.2.2.2 电阻梯，阻值为样机起点。 |
| 8 GND、EP | 接系统 GND，裸焊盘与散热回路就近。 |
| 9 dVdT、10 ILIM、11 MODE、12 SHDN | C32 22 nF 接 dVdT，R12 9.1 kΩ 接 ILIM，另一端均接 GND。MODE 引到 TP2，默认开路，过流持续后锁断。SHDN 引到 TP1，默认依靠芯片内部偏置使能。 |
| 13 IMON、14 FLT、15 PGTH、16 PGOOD | R13 以 0 Ω 将 PGTH 接地，禁用快速恢复并使 PGOOD 保持低。IMON、FLT、PGOOD 标记为不连接。U11 EN 接 VIN_PROT，自行启动。 |
| 17、18 OUT | EFUSE_OUT，C31 1 µF / 100 V 就近去耦，再接分流器高端。C29/C30 同规格，分别接 VIN_FUSED、EFUSE_IN_SYS 到 GND。 |
| 19～24 NC | 按 TPS26630 RGE 表 5-1 核对无外部电气连接。 |

不得把 33 V 工作额定的 SMBJ33A 装在 36 V 稳态输入。保险丝、TVS、负向钳位、UVLO/OVP、限流、软启动及共母线再生条件见 [电源设计](../../docs/06_电源设计.md)。U10 依据 [SLVSE94G](https://www.ti.com/lit/ds/symlink/tps2663.pdf) 与 [SLVUBI8A](https://www.ti.com/lit/ug/slvubi8a/slvubi8a.pdf)。

### U11 与 U12

| 器件针脚 | 网络或起始值 |
|---|---|
| U11 20、21、22 PVIN | VIN_PROT，C20/C21 各 4.7 µF / 100 V X7R 到 GND。布局时就近闭合 PVIN/PGND 回路，偏压后容量及涌流待核。 |
| U11 1～5 SW、6 BOOT | SW 共网经 6.8 µH 候选到 5V_SYS。BOOT 经 470 nF 到 SW。 |
| U11 8 VCC、9 BIAS | VCC 经 2.2 µF 到地且无外部负载。BIAS 接 5V_SYS，近端 1 µF。 |
| U11 10 RT、11 SS/TRK、12 FB | RT 默认开路给 400 kHz。SS/TRK 首调预留并以内部软启动为起点，实测后调整。FB 用 100 kΩ / 24.9 kΩ 起算至 5V_SYS/GND，近端取样。 |
| U11 16 PGOOD、17 SYNC/MODE、18 EN | PGOOD 为开漏，可留经合规电源上拉位。17 默认接地，18 取 VIN_PROT 或按需要设置启停分压，不能悬空。 |
| U11 13～15 AGND、24～26 PGND、DAP | 按 TI 模拟和功率回流规则接同一系统地。 |
| U11 7、23；19、27～30 | 7、23 悬空。19、27～30 按 TI 热设计建议接地铜。 |
| U12 10 AVIN、11/12 PVIN、13 EN | AVIN/PVIN 均为 5V_SYS，近端去耦。EN 由有效 5V_SYS 启用，按启动实测决定是否增加门限。 |
| U12 1～3 SW、14 VOS、5 FB | SW 共网经 2.2 µH 到 3V3_D；VOS 直接在输出端取样。R4/R5 初画为 316 kΩ / 100 kΩ，名义输出 3.328 V，定案前复算容差、纹波与各供电域上下限；PCB 近端取样。 |
| U12 4 PG、7 FSW、8 DEF、9 SS/TR | PG 开漏留上拉/测试位，FSW 和 DEF 首轮接低，SS/TR 接 C27 3.3 nF 到 GND，按 TI §9 核算与实测。 |
| U12 6 AGND、15/16 PGND、EP | 相连到连续系统地，裸焊盘焊接与回流按 TI 布局。 |

U11、U12 依据 [LM76005 Pin Functions](https://www.ti.com/lit/ds/symlink/lm76005.pdf) 和 [TPS62130A Pin Functions](https://www.ti.com/lit/ds/symlink/tps62130.pdf)。U11 36 V/2.5 A 工况使用约 3.29 A 的理想电感峰值作校核起点，电感饱和、输出有效容量、环路和温升仍需实测与选型。

### U13 母线监测

保留 **U13** 位号，目标器件 **INA238AIDGSR**。已放置 DGS 版 C2868250，并以网表回读引脚。R6 为 20 mΩ 双端分流器，PCB 用两根单独的 Kelvin 线接到焊盘内侧。升级固件时重新核对量程与分流校准。

| U13 引脚 | 连接 |
|---|---|
| 1 A1、2 A0 | GND，地址 0x40。 |
| 3 ALERT | 本轮标为不连接，需要硬件告警时再分配上拉和 MCU 输入。 |
| 4 SDA、5 SCL | I2C1 的 U1 PB9/A4、PB8/B4，共用合规上拉。 |
| 6 VS、7 GND | 3V3_D、GND，VS 近端去耦。 |
| 8 VBUS | 分流器下游的 VIN_PROT。 |
| 9 IN−、10 IN+ | Kelvin 分别取 VIN_PROT 侧、EFUSE_OUT 侧；各采样点贴分流电阻焊盘。 |

参考 [INA238 SBOSA58B](https://www.ti.com/lit/ds/symlink/ina238.pdf) 的引脚图、输入额定与测量章节，以及 [阶段 6 设计检查清单](../../docs/10_设计检查清单.md)。

## 接线回读

连接 EDA 后，先确认项目、页和 U1/U10～U13 的 UUID、位号、厂商和原有网络，再增量应用。优先核对每个 3V3_D/GND 球位、隔离 VCORE 网络、MCU_NRST/SWD、U10 源漏方向与 U13 Kelvin。接线完成后从原图读回更新的位号与网表，并执行 ERC。留空定值的保护位需在首次上电前闭合。

## 原理图实施状态

已保存立创项目 **XCore-H7** 的 MCU 和 POWER 页。

- MCU 页已接 SWD、复位按键 SW1、HSE 和 MCU 去耦。J1 为自定义 5 针顺序，依次引出 VTref、SWDIO、GND、SWCLK、NRST。原 ETH 页未接线的 24 MHz 晶体移到 MCU 页，保留 X3 位号，与 C18/C19 组成 HSE。UART8 已保留网络，移除临时排针，针序由项目方统一安排。
- POWER 页的 U10/U13 保留原位号，现为 TI TPS26630RGER / INA238AIDGSR。已接 Q1/Q2、R2–R6、L1/L2、C13–C17。本轮新增 C20/C21 输入电容、C22–C25 共计标称 188 µF 的 5 V 电容组、C26 3.3 V 输出电容、C27 U12 软启动与 C28 U12 AVIN 旁路。
- 已逐脚回读 X3、SW1 和 C18–C28。R9–R13、C29–C32、TP1/TP2 已接并保存。临时 J2 已撤。F1 在 VIN_RAW/VIN_FUSED 之间，D10 从 VIN_FUSED 并到 GND，两者默认不装。
- 撤下临时 UART8 排针后的严格 ERC 有 3 条悬空网络记录，其中 MCU 页 2 条为预留 UART8 网络，POWER 页 1 条。浮空引脚仍有 201 个，POWER 页占 6 个，属于预留状态与告警输出。U10 的 NC 和 U11 的 NC、RT、SS/TRK 已按数据手册作显式开路标记。最新整板 ERC 和布局前结论见 [原理图审查](../../docs/10_设计检查清单.md)。
- 首次上电前，补齐保险丝、TVS 和其他预留外围，复核 eFuse 试装值与实际瞬态。按共母线瞬态验证保护裕量，校核 Buck 有效容量、稳定性与负载阶跃，并验证 HSE 起振。Ethernet 转接板延后。


## INA238 总线接线回读

| 网络 | MCU 与 INA238 对应 | 已接上拉 |
|---|---|---|
| I2C1_SCL | U1 B4/PB8，U13 5 脚 | R7，4.7 kΩ 到 3V3_D |
| I2C1_SDA | U1 A4/PB9，U13 4 脚 | R8，4.7 kΩ 到 3V3_D |

本板已有一组上拉，沿用 R7/R8（UNI-ROYAL 0603WAF4701T5E，C23162）。已将原理图上误接的 PC11/B8、PC10/B9 两根线迁至 PB8/B4、PB9/A4，并回读确认旧球位释放。依据 [ST DS12110](https://www.st.com/resource/en/datasheet/stm32h743vi.pdf) 图 6 和复用表。建议首测用 100 kHz，扩展线束接入后实测上升时间并计入外部并联上拉。按 0.8473 × R × C 的 30%–70% 上升时间公式，4.7 kΩ 对应 100 kHz 的 1 µs 上限约为 251 pF，400 kHz 的 300 ns 上限约为 75 pF，均为标称计算。依据 [NXP UM10204](https://www.nxp.com/docs/en/user-guide/UM10204.pdf) 与 [TI INA238](https://www.ti.com/lit/ds/symlink/ina238.pdf)。
