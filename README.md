# MiniFly FreeRTOS Laser Altitude Telemetry

> **Course Project — Microcomputer and Embedded Systems (Fall 2025)**
> Southern University of Science and Technology (SUSTech) | **Final Grade: A+ (97 / 100)**

An end-to-end embedded firmware architecture analysis and real-time laser altitude telemetry extension built on the **ALIENTEK MiniFly** dual-core quadrotor and handheld remote-controller platform.

---

## Documents (English)

- **Technical Report (PDF — Preview in Browser):** [docs/MiniFly_FreeRTOS_Altitude_Telemetry_Report_EN.pdf](docs/MiniFly_FreeRTOS_Altitude_Telemetry_Report_EN.pdf)  
  *(Editable DOCX: [docs/MiniFly_FreeRTOS_Altitude_Telemetry_Report_EN.docx](docs/MiniFly_FreeRTOS_Altitude_Telemetry_Report_EN.docx))*
- **Final Defense Slides (PDF — Preview in Browser):** [slides/MiniFly_FreeRTOS_Altitude_Telemetry_Slides_EN.pdf](slides/MiniFly_FreeRTOS_Altitude_Telemetry_Slides_EN.pdf)  
  *(Editable PPTX with embedded flight-test videos: [slides/MiniFly_FreeRTOS_Altitude_Telemetry_Slides_EN.pptx](slides/MiniFly_FreeRTOS_Altitude_Telemetry_Slides_EN.pptx))*

---

## Project Overview

This project combines a full-stack embedded systems analysis of the MiniFly micro-quadrotor—covering analog joystick ADC conditioning, edge-triggered HMI rendering, dual-core heterogeneous scheduling under FreeRTOS, and 500 Hz cascaded dual-loop PID attitude stabilization—with an **independently designed real-time laser altitude telemetry pipeline**.

The telemetry extension continuously queries the onboard **VL53Lxx** Time-of-Flight (ToF) laser rangefinder over I2C, packs 1-byte-aligned ATKP frames, streams bytes from SRAM to USART via **zero-copy STM32 DMA1 Stream6** (0% CPU overhead so the 500 Hz PID inner loop is never disrupted), relays packets across a 2.4 GHz RF link (`NRF51822` ↔ `NRF24L01`), and renders live altitude readouts (`LASER H: 87 cm`, `93 cm`, `172 cm`) at **500 ms refresh intervals** on the remote controller's **SPI SSD1306 OLED** display.

---

## Hardware Architecture

| Subsystem | MCU / SoC | Peripherals & Interfaces | Role |
| :--- | :--- | :--- | :--- |
| **Air-Side Flight Controller (UAV)** | **STM32F411** (ARM Cortex-M4F with FPU) | **MPU9250 / MPU6500** 6-axis IMU (I2C), **VL53Lxx** laser ToF rangefinder (I2C), TIM2/TIM4 PWM motor drivers (M1–M4), USART2 + **DMA1 Stream6** | 100 Hz outer-loop angle PID, 500 Hz inner-loop rate PID, AHRS fusion, VL53Lxx acquisition, zero-copy DMA telemetry TX |
| **Air-Side RF Coprocessor** | **NRF51822** (ARM Cortex-M0) | 2.4 GHz RF transceiver, UART link to STM32F411, PMIC | Offloads 2.4 GHz wireless protocol stack and power management from the primary flight controller |
| **Ground-Side Remote Controller** | **STM32 MCU** | Dual analog joysticks (ADC), **NRF24L01** 2.4 GHz RF transceiver, **SSD1306 OLED** over SPI, `Key_R` mode button | Joystick flight-control TX, FreeRTOS 500 ms telemetry polling, interrupt-driven RF RX/TX queues, live OLED altitude UI |

---

## Division of Team Contributions

| Team Member | Ownership & Key Engineering Contributions |
| :--- | :--- |
| **Yitao Zeng** *(Ground-Station / Remote-Controller Firmware & OLED UI)* | • Designed the ground-station telemetry request loop using the FreeRTOS system tick timer (`500 ms` periodic polling via `sendRmotorCmd(CMD_GET_MSG, NULL)`).<br>• Implemented ATKP request/response handling and NRF24L01 RF transmit/receive FreeRTOS queues (`txQueue`, `rxQueue`) driven by `RX_DR` interrupts.<br>• Built the blocking packet parser task (`radiolinkDataProcessTask` → `atkpAnalyze()` → `miniFlyMsgACKProcess()`) to unpack `UP_REMOTOR` / `ACK_MSG` frames into `MiniFlyMsg_t`.<br>• Developed the `Key_R` button-switched `height_ui` screen and register-level SPI SSD1306 OLED rendering pipeline (`print_height()` → `sprintf()` → `oled_showString()` → `oledGram[x][page]` → `oled_refreshGram()` → `OLED_SPI->DR`).<br>• Analyzed joystick ADC deadband/normalization, `havebackToCenter` edge-triggered HMI lock state, and bitmap rendering. |
| **Yixiang Xu** *(Air-Side / UAV Firmware & Zero-Copy DMA Transport)* | • Integrated the **VL53Lxx** laser Time-of-Flight rangefinder over I2C and refactored `sendMsgACK()` in `remoter_ctrl.c`.<br>• Defined the `__packed` 1-byte-aligned `MiniFlyMsg_t` telemetry structure to guarantee bit-exact wire serialization between SRAM and over-the-air ATKP frames.<br>• Implemented memory-safe global SRAM buffering (`sendBuffer` → `dmaBuffer`) and **STM32 DMA1 Stream6** zero-copy UART TX with Transfer Complete (`TC`) interrupt semaphore synchronization.<br>• Analyzed the dual-core STM32F411 + NRF51822 hardware architecture, FreeRTOS task priorities/queues, and 100 Hz / 500 Hz cascaded PID control loop. |

---

## End-to-End Telemetry System Architecture

```mermaid
flowchart LR
    subgraph Ground["Ground Station — MiniFly Handheld Remote Controller (STM32 + FreeRTOS)"]
        UI["UI Task (500 ms Tick Timer)<br/>sendRmotorCmd(CMD_GET_MSG)"]
        TXQ["FreeRTOS txQueue"]
        NRF_TX["NRF24L01 2.4 GHz TX"]
        NRF_RX["NRF24L01 2.4 GHz RX<br/>(RX_DR Interrupt)"]
        RXQ["FreeRTOS rxQueue"]
        PARSER["radiolinkDataProcessTask<br/>atkpAnalyze() -> miniFlyMsgACKProcess()"]
        OLED["Key_R -> height_ui -> print_height()<br/>oledGram -> SPI SSD1306 OLED (500 ms)"]
    end

    subgraph Air["Air Side — ALIENTEK MiniFly Quadrotor (Dual-Core Heterogeneous)"]
        NRF51_RX["NRF51822 (Cortex-M0)<br/>2.4 GHz RF RX -> UART"]
        F411["STM32F411 (Cortex-M4F)<br/>remoter_ctrl.c / sendMsgACK()"]
        VL53["VL53Lxx ToF Laser<br/>Rangefinder (I2C)"]
        DMA["STM32 DMA1 Stream6<br/>Zero-Copy SRAM -> USART2 DR (0% CPU)"]
        NRF51_TX["NRF51822 (Cortex-M0)<br/>UART -> 2.4 GHz RF TX"]
    end

    UI --> TXQ --> NRF_TX
    NRF_TX -- "2.4 GHz ATKP Request" --> NRF51_RX
    NRF51_RX --> F411
    VL53 -- "I2C Distance (cm)" --> F411
    F411 -- "__packed MiniFlyMsg_t -> dmaBuffer" --> DMA
    DMA -- "USART2 TX (TC IRQ)" --> NRF51_TX
    NRF51_TX -- "2.4 GHz ATKP ACK_MSG" --> NRF_RX
    NRF_RX --> RXQ --> PARSER --> OLED
```

---

## Physical Flight-Test Verification

Live hardware verification photos extracted from Slide 19 of the final defense deck, confirming real-time 500 ms laser altitude telemetry on the handheld remote controller's SSD1306 OLED during flight and bench testing:

<table>
  <tr>
    <td align="center" width="50%">
      <img src="assets/flight_test_oled_87cm.jpg" alt="Indoor hallway flight test showing LASER H: 87 cm on OLED" height="420" />
      <br />
      <sub><strong>Indoor Flight Test:</strong> MiniFly hovering in corridor while handheld SSD1306 OLED displays live <code>LASER H: 87 cm</code> (refreshed every 500 ms).</sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/bench_demo_oled_172cm.png" alt="Close-up hardware telemetry demo showing LASER H: 172 cm on OLED" height="420" />
      <br />
      <sub><strong>Close-Up Telemetry Verification:</strong> Live VL53Lxx rangefinder reading streamed over 2.4 GHz RF and rendered on the remote controller OLED (<code>LASER H: 172 cm</code>; <code>93 cm</code> also verified in Slide 18).</sub>
    </td>
  </tr>
</table>

---

## Key Technical Highlights

- **Deterministic Flight Control:** `STABILIZER` and `RADIOLINK` run at FreeRTOS Priority 5 (highest), protecting the **100 Hz outer angle loop** and **500 Hz inner angular-rate PID loop** from lower-priority sensor/expansion tasks.
- **Zero-Copy Air-Side Telemetry:** `STM32 DMA1 Stream6` transfers packed ATKP frames directly from static SRAM (`dmaBuffer`) to `USART2->DR` on hardware `TXE` handshakes with **0% CPU utilization**, followed by a `TC` interrupt semaphore release.
- **Atomic Inter-Task Communication:** FreeRTOS message queues (`txQueue`, `rxQueue`, IMU queues) eliminate torn-read race conditions across preemptive tasks.
- **Responsive Ground-Station HMI:** `Key_R` toggles into `height_ui`, rendering formatted ASCII strings via `oledGram[x][page]` and SPI register writes (`OLED_SPI->DR`) at a steady **500 ms refresh rate** with zero observable impact on control responsiveness.

---

## Repository Structure

```text
MiniFly-FreeRTOS-Laser-Altitude-Telemetry/
├── README.md
├── assets/
│   ├── flight_test_oled_87cm.jpg
│   └── bench_demo_oled_172cm.png
├── docs/
│   ├── MiniFly_FreeRTOS_Altitude_Telemetry_Report_EN.docx
│   └── MiniFly_FreeRTOS_Altitude_Telemetry_Report_EN.pdf
└── slides/
    ├── MiniFly_FreeRTOS_Altitude_Telemetry_Slides_EN.pptx
    └── MiniFly_FreeRTOS_Altitude_Telemetry_Slides_EN.pdf
```
