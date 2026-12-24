<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" alt="Youssef Ben Dhaou, embedded software and firmware: STM32, ESP32, Zephyr, QNX" width="100%">
</picture>
</p>

I write firmware and real-time software: bootloaders, sensor drivers, and systems that keep running when one part fails. I am a final-year engineering student in industrial electronics at ENISo (Sousse, Tunisia), with two embedded software internships at Capgemini Engineering.

**Looking for a 4 to 6 month end-of-studies internship from February 2027** in embedded software, firmware or IoT. Open to relocation worldwide, or remote.

**[Contact me on LinkedIn](https://www.linkedin.com/in/youssef-ben-dhaou1)**

## Selected projects

**[PredictMotor](https://github.com/youssef-bendhaou/PREDICT_MOTOR)**<br>
Motor test bench for predictive maintenance. The firmware measures vibration, speed, current and temperature; a monitoring server, currently fed by a simulator, stores and displays them live.<br>
`C` `Zephyr` `ESP32` `MQTT` `InfluxDB` `Grafana` `Docker`

**[Fault-tolerant system on QNX](https://github.com/youssef-bendhaou/qnx-neutrino-automotive-cockpit)**<br>
Isolated processes that exchange data by message passing. A crashed or frozen process is detected and restarted while the critical one keeps running.<br>
`C` `QNX Neutrino` `IPC` `SCHED_FIFO` `HAM`

**[STM32 firmware over the air](https://github.com/youssef-bendhaou/stm32-fota-project)**<br>
Custom STM32 bootloader that receives new firmware from an ESP32 gateway, writes it to Flash and starts it.<br>
`C` `C++` `STM32F401` `ESP32` `UART` `MQTT`

**[Zephyr sensor display](https://github.com/youssef-bendhaou/ZEPHYR)**<br>
Reads an MPU6050 motion sensor and draws on a Nokia 5110 screen, with a minimal PCD8544 display driver included.<br>
`C` `Zephyr` `Devicetree` `I2C` `SPI`

## Experience

**Embedded software intern, Capgemini Engineering** · Tunis · June to September 2026<br>
Real-time, fault-tolerant software on QNX Neutrino: process isolation, message-passing IPC, watchdog with automatic restart, fault-injection tests.

**Embedded software intern, Capgemini Engineering** · Tunis · June to August 2025<br>
Firmware over the air: bare-metal STM32 bootloader in C, with an ESP32 receiving the firmware over Wi-Fi and MQTT.

## Tools I use

- **Languages:** C, C++, Python, MATLAB
- **Real-time systems:** Zephyr, FreeRTOS, QNX Neutrino
- **Hardware:** STM32, ESP32, Raspberry Pi, ST-Link/SWD, logic analyzer, Altium
- **Protocols:** UART, SPI, I2C, CAN, MQTT
- **Build and data:** Git, CMake, Docker, InfluxDB, Grafana

**Learning now:** embedded Linux with [Buildroot](https://github.com/youssef-bendhaou/buildroot-youssef), and machine learning on microcontrollers (TinyML).

**Languages spoken:** Arabic (native), French and English (professional).

The signal in the banner is my first name, sent as UART 8N1 frames.
