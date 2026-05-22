# Raspberry Pi I2C Sensor Development / 树莓派 I2C 传感器开发

> **English**: A practical guide and driver collection for I2C sensor development on Raspberry Pi 4B / Zero, based on real-world projects with BMI270 (6-axis IMU) and MAX30205 (temperature sensor).
>
> **中文**: 基于 BMI270（6轴 IMU）和 MAX30205（温度传感器）实际项目的树莓派 I2C 传感器开发实战指南与驱动合集。

---

## Project Overview / 项目概览

| English | 中文 |
|---------|------|
| This project contains complete drivers and documentation for two I2C sensors running on Raspberry Pi 4B: | 本项目包含运行在树莓派 4B 上的两个 I2C 传感器的完整驱动和文档： |
| - **BMI270**: A 6-axis IMU (accelerometer + gyroscope) with temperature sensor | - **BMI270**: 6轴惯性测量单元（加速度计 + 陀螺仪），带温度传感器 |
| - **MAX30205**: A high-precision digital temperature sensor | - **MAX30205**: 高精度数字温度传感器 |
| | |
| **Key challenges solved**: | **解决的关键问题**： |
| - BMI270 connected to non-standard GPIO pins (GPIO8/9) via software I2C (bit-banging) | - BMI270 通过软件 I2C（bit-banging）连接到非标准 GPIO 引脚（GPIO8/9） |
| - MAX30205 on standard I2C-1 bus (GPIO2/3) | - MAX30205 连接在标准 I2C-1 总线（GPIO2/3） |
| - Performance benchmarking: C vs Python driver comparison | - 性能基准测试：C 语言与 Python 驱动对比 |
| - Flask web interface for real-time sensor monitoring | - Flask Web 界面实时传感器监控 |

---

## Hardware Wiring / 硬件接线

| Signal / 信号 | BCM GPIO | Physical Pin / 物理引脚 | Device / 设备 | Bus Type / 总线类型 |
|---------------|----------|------------------------|---------------|-------------------|
| SDA | GPIO2 | **Pin 3** | MAX30205 | Standard I2C-1 / 标准 I2C-1 |
| SCL | GPIO3 | **Pin 5** | MAX30205 | Standard I2C-1 / 标准 I2C-1 |
| SDA | GPIO8 | **Pin 24** | BMI270 | Software I2C (gpiod) / 软件 I2C |
| SCL | GPIO9 | **Pin 21** | BMI270 | Software I2C (gpiod) / 软件 I2C |
| GND | — | Pin 6/9/14/20/25/30/34/39 | Both / 两者 | — |
| 3.3V | — | Pin 1/17 | Both / 两者 | — |

> **Note / 注意**: GPIO8/9 are also SPI0 CE0/MISO. Avoid conflicts if using SPI devices simultaneously.
>
> **注意**: GPIO8/9 同时也是 SPI0 的 CE0/MISO。如果同时使用 SPI 设备，需避免冲突。

---

## Repository Structure / 仓库结构

```
team_skill/
├── README.md                          # This document / 本文档
├── raspberry-pi-i2c-SKILL.md          # Single-file skill version / 单文件 skill 版本
└── claude-skills/
    └── raspberry-pi-i2c/
        └── SKILL.md                   # Complete skill with full details / 完整 skill 文档
```

---

## Driver Collection / 驱动合集

### 1. BMI270 (6-Axis IMU / 6轴惯性测量单元)

| Feature / 特性 | Python / Python 版 | C / C 版 |
|----------------|-------------------|----------|
| Bus / 总线 | GPIO8/9 (Software I2C) | `/dev/i2c-1` (original) |
| Library / 库 | `gpiod` bit-banging | `linux/i2c-dev.h` |
| Config Load / Config 加载 | Burst write, 256 pages × 32 bytes | Burst write, 256 pages × 32 bytes |
| Real-time Data / 实时数据 | Accel + Gyro + Temp | Accel + Gyro + Temp |
| Web Interface / Web 界面 | Flask (`/api/data`) | CLI output |
| Max Sampling Rate / 最高采样率 | ~250 Hz | ~700 Hz (standard I2C) |

**Key Register Reference / 关键寄存器参考**:

| Register / 寄存器 | Address / 地址 | Value / 常用值 | Description / 说明 |
|-------------------|---------------|---------------|-------------------|
| CHIP_ID | 0x00 | 0x24 | Device ID / 设备标识 |
| INTERNAL_STATUS | 0x21 | 0x01 (ready) | Init status / 初始化状态 |
| ACC_CONF | 0x40 | 0x0A | ODR=200Hz / 输出数据率 200Hz |
| ACC_RANGE | 0x41 | 0x03 | ±16g |
| GYR_CONF | 0x42 | 0x0A | ODR=200Hz / 输出数据率 200Hz |
| GYR_RANGE | 0x43 | 0x00 | ±2000 dps |
| PWR_CONF | 0x7C | 0x00 | Disable power save / 禁用省电模式 |
| PWR_CTRL | 0x7D | 0x07 | Enable Acc+Gyr+Temp / 启用所有传感器 |
| CMD | 0x7E | 0xB6 | Soft reset / 软复位 |
| INIT_CTRL | 0x59 | 0x00 → 0x01 | Config load control / Config 加载控制 |
| INIT_DATA | 0x5E | — | Config burst write target / Config 块写入目标 |

### 2. MAX30205 (Temperature Sensor / 温度传感器)

| Feature / 特性 | Python / Python 版 | C / C 版 |
|----------------|-------------------|----------|
| Bus / 总线 | I2C-1 (`smbus2`) | `/dev/i2c-1` |
| I2C Address / 地址 | 0x48 | 0x48 |
| Precision / 精度 | ±0.1°C | ±0.1°C |
| Resolution / 分辨率 | 0.0039°C | 0.0039°C |
| Temperature Formula / 温度公式 | `raw / 256.0` | `raw / 256.0f` |
| Performance / 性能 | ~1-2 ms/read | ~1-2 ms/read |

---

## Performance Insights / 性能洞察

| English | 中文 |
|---------|------|
| **The bottleneck is NOT the language.** | **瓶颈不是编程语言。** |
| Both Python (`smbus2`) and C (`ioctl`) achieve similar read speeds (~1.3ms per transaction) because the Linux kernel I2C subsystem is the limiting factor. | Python (`smbus2`) 和 C (`ioctl`) 的读取速度差不多（单次约 1.3ms），因为 Linux 内核 I2C 子系统才是瓶颈。 |
| **Bit-banging is significantly slower.** | **Bit-banging 明显更慢。** |
| Software I2C via `gpiod` achieves only ~250 Hz effective rate due to microsecond-level GPIO toggle delays. | 通过 `gpiod` 的软件 I2C 由于微秒级 GPIO 翻转延时，有效速率只有约 250 Hz。 |
| **For 200 Hz+ continuous sampling**, BMI270 must use standard I2C-1 (pins 3/5) with C + block reads. | **要达到 200 Hz+ 连续采样**，BMI270 必须使用标准 I2C-1（pin3/5），配合 C 语言 + 块读取。 |

---

## Usage / 使用方式

### Claude Code Skill

```bash
# Load the skill / 加载 skill
/raspberry-pi-i2c
```

### Local Clone / 本地克隆

```bash
git clone https://github.com/ntsmzt2009/zt-skills.git ~/.claude/skills/zt-skills
```

---

## Data Sources & References / 数据来源与参考

| Source / 来源 | URL |
|--------------|-----|
| Raspberry Pi Official GPIO Documentation / 树莓派官方 GPIO 文档 | https://www.raspberrypi.com/documentation/computers/raspberry-pi.html |
| pinout.xyz Interactive Pinout / 交互式引脚图 | https://pinout.xyz/ |
| Bosch BMI270 Datasheet / 数据手册 | https://www.bosch-sensortec.com/media/boschsensortec/downloads/datasheets/bst-bmi270-ds000.pdf |
| Maxim MAX30205 Datasheet / 数据手册 | https://www.analog.com/en/products/max30205.html |
| libgpiod Kernel Documentation / 内核文档 | https://git.kernel.org/pub/scm/libs/libgpiod/libgpiod.git/ |

---

## Project Background / 项目背景

| English | 中文 |
|---------|------|
| This skill is distilled from a real hardware debugging session involving: | 本 skill 提炼自一次真实的硬件调试过程，涉及： |
| - Flying-wire BMI270 to GPIO8/9 (originally SPI pins) | - 将 BMI270 飞线到 GPIO8/9（原本是 SPI 引脚） |
| - Discovering that kernel `i2c-gpio` overlay lacks internal pull-up support | - 发现内核 `i2c-gpio` overlay 不支持内部上拉电阻 |
| - Implementing Python `gpiod` SMBus-compatible wrapper for bit-banging | - 用 Python `gpiod` 实现 SMBus 兼容的 bit-banging 包装层 |
| - Creating C bit-banging driver and rolling back due to ~14 Hz performance | - 创建 C 语言 bit-banging 驱动，后因性能仅 ~14 Hz 而回滚 |
| - Benchmarking MAX30205 C driver against Python (nearly identical) | - 对 MAX30205 C 驱动与 Python 进行性能对比（几乎相同） |
| - Building Flask web dashboard for dual-sensor real-time monitoring | - 构建 Flask Web 仪表盘实现双传感器实时监控 |

---

## Changelog / 更新记录

| Date / 日期 | Change / 更新内容 |
|-------------|------------------|
| 2026-05-22 | Initial release: BMI270 + MAX30205 driver documentation / 初始版本：BMI270 + MAX30205 驱动文档 |

---

*Maintained by ntsmzt / 维护者: ntsmzt*
