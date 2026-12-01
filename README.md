# Hi, I'm Bassam 👋

Electrical and Computer Engineering student at the **University of Washington Seattle** (GPA: 3.78, graduating May 2028). I design power and embedded hardware: motor drivers, DC-DC converters and microcontroller boards, taking them from part selection and schematic through layout, fab, soldering and bench bring-up.

Incoming **Avionics Engineering Intern at Vast** (Jan 2027).

---

## 💼 Experience

**Avionics Engineering Intern (Incoming)** · Vast · Jan 2027

**Electronics Hardware Engineer** · Advanced Robotics at UW (ARUW) · Sep 2026 – Present
Designing a 145 W synchronous boost converter for a 48 V robot motor.

**Electronics Hardware Engineer** · Husky Robotics · Sep 2026 – Present
Designing a 6-layer BLDC motor ESC, from part selection to bench debugging.

---

## 🔧 What I Work With

**Hardware**
`Altium` `KiCad` `LTspice` `2/4/6-layer PCB layout` `DC-DC converters` `Gate drivers` `FPGA` `Oscilloscope` `Logic analyzer` `SMD Soldering`

**Languages**
`SystemVerilog` `C` `C++` `Python` `MATLAB` `Java`

**Software & Tools**
`OpenCV` `PySerial` `NumPy` `SolidWorks` `Fusion 360` `Git` `JLCPCB`

---

## ⚡ PCB Projects

### 🌀 [BLDC Motor ESC](https://github.com/bassammorsy/bldc-motor-esc) · Husky Robotics
Three-phase brushless motor controller designed in Altium: STM32G431, DRV8320S smart gate driver and three CSD88599Q5DC 60 V half-bridge power blocks on a 6-layer, 50 × 30 mm board with 100 parts on both sides. Power blocks sit right at the motor pads to keep the switching loops small, with an LMR36015 buck + LDO logic supply and LM66100 USB-C power ORing.

### 🔋 [Synchronous Boost Converter](https://github.com/bassammorsy/synchronous-boost-converter) · ARUW
145 W converter that lifts a 6S battery (20–26.1 V) to 29 V at 5 A for a 48 V Damiao motor. LM5123-Q1 in forced PWM with two NTMFS5C670NL MOSFETs so motor regen flows back into the battery. Power stage and Type II compensation sized with TI's calculator, simulated in LTspice, laid out as a 4-layer, 46 × 46 mm board in Altium.

### ✈️ [STM32F405 Quadcopter Flight Controller](https://github.com/bassammorsy/stm32-flight-controller)
4-layer, 74 × 108 mm flight controller designed from scratch in KiCad for 4S–6S LiPo input. Integrated an ICM-42688-P IMU, BMP388 barometer, QMC5883L magnetometer, SAM-M10Q GPS and AT7456E OSD across SPI, I2C and UART. Two-stage power tree (TPS54360 buck → SPX3819 LDO) with dividers, UVLO and compensation calculated from datasheets; hand routed and assembled by JLCPCB (5 boards for about $272).

### 🔌 [MSPM0 USB Development Board](https://github.com/bassammorsy/MSPM0-USB-Development-Board)
2-layer PCB featuring the TI MSPM0 microcontroller with USB-C via a CH340 UART bridge. Routed 61 nets across 205 pads with dual-layer GND copper pour and an I2C header breakout.

---

## 🛠️ Other Projects

### 🚗 [Autonomous Line-Following Car](https://github.com/bassammorsy/Autonomous-Line-Following-Car)
Designed a custom IR sensor-array PCB in KiCad, fabricated by JLCPCB and hand soldered, plus a 3D-printed Fusion 360 chassis with integrated motor mounts and PCB standoffs.

### 🔴 [Automatic Laser Tracking Device](https://github.com/bassammorsy/Automatic-Laser-Tracking-Device)
Real-time computer vision targeting system. Python/OpenCV pipeline tracks colored objects or faces, maps target pixel coordinates to servo angles, and streams commands over serial at 115200 baud to a pan-tilt laser turret.

### 🤖 LiDAR Maze-Mapping Car *(Boring Robotics Club)*
Designed a SystemVerilog UART receiver and RTL compute pipeline on an FPGA to deserialize and process 32-bit LiDAR data streams, passing distance metrics to the navigation controller over UART.

---

## 📫 Let's Connect
[![LinkedIn](https://img.shields.io/badge/LinkedIn-bassam--morsy-blue?style=flat&logo=linkedin)](https://linkedin.com/in/bassam-morsy)
[![Email](https://img.shields.io/badge/Email-bassam.morsy.m@gmail.com-red?style=flat&logo=gmail)](mailto:bassam.morsy.m@gmail.com)
