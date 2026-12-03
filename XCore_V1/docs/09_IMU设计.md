# XCore V1.0 · BMI088 接线

沿用 U9 BMI088（C194919）。按 Bosch Rev 1.9 表 14 和图 8 使用四线 SPI，连接 STM32 SPI1。外部扩展共用 SCK、MOSI、MISO。

```mermaid
flowchart TD
    MCU["STM32 SPI1"] --> BUS["共用 SCK、MOSI、MISO"]
    BUS --> BMI["BMI088 双传感器"]
    BUS --> EXT["外部 SPI 扩展"]
    MCU -->|"PE4 / PE5"| CS["BMI088 双片选"]
    BMI -->|"PE3 / PC13"| IRQ["双数据就绪中断"]
```

| U9 引脚 | 连接 |
|---|---|
| SCK(8)、SDI(9) | U1 PB3/A7、PD7/D6。 |
| SDO1(15)、SDO2(10) | 两脚共接 U1 PB4/A6（MISO），按 Bosch 图 8。 |
| CSB1(14) / CSB2(5) | PE4/C3（加速度）、PE5/D3（陀螺），分别上拉，复位期间默认不选。 |
| INT1(16) / INT3(12) | PE3/B3 EXTI3（加速度）、PC13/A2 EXTI13（陀螺）。INT2(1)、INT4(13) 留空。 |
| PS(7)、NC(2)、GNDA(4)、GNDIO(6) | 按图 8 接 GND，PS 选择陀螺的 SPI 接口。 |
| VDD(3)、VDDIO(11) | 3.3 V 就地滤波并按 Bosch 推荐分别配置 100 nF 近端去耦，封装回流直接回地。 |

加速度计上电默认 I²C，初始化通过 CSB1 上升沿切换到 SPI，可执行一次有意的 dummy read。加速度计后续 SPI 读按数据手册处理 dummy byte，陀螺使用自己的协议。SPI 初始速率保守，Bosch 表 12 的 10 MHz 上限附带 25 pF 负载条件。外接设备不得在未片选状态驱动 MISO。控制软件给 IMU 读取留调度窗口，外部设备限制长事务和中断占用。

U9 靠机械参考方向或板的有效刚性区，避开电感、开关节点、线束受力、板边悬臂和紧固孔。丝印标贴装 Pin 1 与 +X/+Y，补 PCB 正面 +Z 定义和整机坐标变换。留 IMU 电源、CS 和 INT 近端测点，SPI 高速线上控制探测支路。出处为 [Bosch BMI088 原厂手册](https://www.bosch-sensortec.com/media/boschsensortec/downloads/datasheets/bst-bmi088-ds001.pdf) §3、§6、§7 与 [Bosch Shuttle Board 参考图](https://www.bosch-sensortec.com/media/boschsensortec/downloads/shuttle_board_flyer/application_board_3_1/bst-bmi088-sf000.pdf#page=2)。

## 原理图回读

U9 的 16 个引脚已按表逐脚回读。INT2/INT4 标为未连接。FB2 将 3V3_D 滤至 3V3_IMU，C43/C44 各 100 nF / 10 V 就地旁路，C45 提供 4.7 µF / 10 V 支路储能，均为 0603。R32/R33 各 10 kΩ，将双片选上拉到 3V3_IMU。SPI1 和双中断已接到 MCU。SPI1 共享总线、外部片选和外部中断保留网络，不分配排针脚序。
