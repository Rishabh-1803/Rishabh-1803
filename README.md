<h1 align="center">Hi 👋, I'm Rishabh Shah</h1>

<h3 align="center">
Embedded Systems &amp; Firmware Engineer • Electronics &amp; Communication Engineering (2027)
</h3>

<p align="center">
Building reliable embedded systems from silicon and bare-metal bootloaders to Linux kernel drivers.
</p>

<p align="center">
<img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&size=22&pause=1000&center=true&vCenter=true&width=680&lines=Embedded+Firmware+Engineer;Embedded+Linux+%26+Kernel+Driver+Dev;STM32+%7C+ESP32-S3+%7C+ARM64+Developer;FreeRTOS+%7C+Yocto+Scarthgap+%7C+Buildroot;Always+Building+Something+Low-Level" />
</p>

<p align="center">
  <a href="https://portfolio.rishabh180306.workers.dev" target="_blank">🌐 Live Portfolio Website</a> &nbsp;•&nbsp;
  <a href="https://linkedin.com/in/rishabh-shah-" target="_blank">💼 LinkedIn</a> &nbsp;•&nbsp;
  <a href="mailto:rishabh180306@gmail.com">📧 Email</a>
</p>

---

# 👨‍💻 About Me

- 🎓 Final-year **B.E. Electronics & Communication Engineering** student at **L.D. College of Engineering, Ahmedabad** (2023–2027 batch, CGPA `8.30 / 10`)
- ✅ Completed the **Advanced Embedded Linux Development Specialization** (CU Boulder · Coursera, Dec 2026 — Buildroot, Linux Kernel Programming &amp; Yocto Project, Embedded System Topics &amp; Projects)
- 🔬 Completed an **ASIC RTL-to-GDSII Digital Design &amp; Verification Internship** at **eInfochips (an Arrow company)** using Verilog, VHDL &amp; Synopsys EDA tools
- 💻 Focusing on **Linux Kernel Drivers, Bare-Metal ARM Cortex-M Bootloaders, FreeRTOS Dual-MCU Systems, and Secured ESP32-S3 IoT Firmware**
- 🔭 Currently validating **MorseMouse** on physical Raspberry Pi 4 hardware and expanding **interrupt-driven STM32F4 peripheral drivers**
- 📫 Reach me at **rishabh180306@gmail.com** or visit [**portfolio.rishabh180306.workers.dev**](https://portfolio.rishabh180306.workers.dev)

---

# 🛠️ Technical Stack

### Programming Languages &amp; HDL
<p>
  <img src="https://skillicons.dev/icons?i=c,cpp,python,bash,linux,git,cmake" alt="Languages & Core Tools" />
</p>

`C` · `Embedded C` · `C++` · `ARM Assembly` · `Verilog` · `VHDL` · `Python` · `Bash` · `GNU Linker Scripts (.ld)`

### Platforms &amp; RTOS / OS
- **Microcontrollers &amp; SoCs**: `STM32F411 (ARM Cortex-M4)` · `ESP32-S3` · `ESP32` · `AVR (ATmega328P)` · `Raspberry Pi 4 (ARM64)` · `QEMU ARM64`
- **Firmware &amp; RTOS**: `FreeRTOS` (tasks, queues, mutexes, event groups, timers, watermarks) · `ESP-IDF` · `STM32Cube HAL/LL` · `Bare-Metal Bootloaders` · `SCB->VTOR` · `IWDG` · `NVS / LittleFS`
- **Embedded Linux &amp; Security**: `Linux Kernel Modules (hid_morse_kbd.ko)` · `Input Subsystem (evdev, /dev/uinput)` · `Character Devices (/dev/morse_hid)` · `SysV Daemons` · `Yocto Scarthgap` · `Buildroot` · `Ed25519 (Monocypher)`

### Protocols, Tooling &amp; VLSI
- **Peripherals &amp; Buses**: `UART (USART2 115200 8N1 YMODEM)` · `USB CDC` · `SPI` · `I²C` · `1-Wire` · `GPIO / ADC / PWM` · `MQTT` · `HTTP / REST` · `InfluxDB`
- **Debug &amp; Verification**: `STM32CubeIDE` · `ST-Link V2 (SWD)` · `OpenOCD` · `GDB` · `Oscilloscope` · `Logic Analyzer` · `Synopsys Design Compiler / STA`

---

# 🚀 Featured Engineering Projects

*(Ordered by low-level engineering depth and system complexity)*

### 1. 🐧 [MorseMouse: Linux Kernel Input Handler &amp; Virtual Keyboard](https://github.com/Rishabh-1803/Morse-Mouse)
> **Linux 6.6 · Kernel C · Character Device ABI v1 · Yocto Scarthgap · `/dev/uinput` · QEMU ARM64 / RPi4**
- Engineered an out-of-tree Linux kernel input handler (`hid_morse_kbd.ko`) with bounded event queueing, shared kernel-side Morse FSM, `/dev/uinput` virtual keyboard injection, and clean USB hotplug lifecycle.
- Built a versioned diagnostic character device (`/dev/morse_hid`, 128-record ring buffer, `poll`/`ioctl`) paired with the `morsed` SysV daemon, read-only terminal HUD (`morse_hud_client`), **110 passing automated tests** (52 FSM checks + 58 shared vectors), and packaged **`v0.4.0`** Yocto images for QEMU ARM64 (`6.6.151`, automated smoke tests) and Raspberry Pi 4 (`6.6.63-v8`, offline-verified BCM43455 Wi-Fi).

### 2. 🔐 [STM32 Custom Secure Bootloader](https://github.com/Rishabh-1803/STM32-Custom-Bootloader)
> **STM32F411CEU6 (ARM Cortex-M4) · Bare-Metal C · Ed25519 + ChaCha20-Poly1305 (F4E1) · USB CDC &amp; USART2 YMODEM · IWDG · Offline Signing**
- Partitioned 512 KiB flash into a 64 KiB bootloader (`0x08000000`), 64 KiB active app (`0x08010000` via `SCB->VTOR`), 128 KiB confirmed signed backup (`0x08040000`), and 128 KiB staging candidate (`0x08060000`).
- Implemented unified **USB CDC &amp; USART2 YMODEM-CRC** staging with Monocypher Ed25519 signature + `F4E1` **ChaCha20-Poly1305** encrypted envelopes (reached v10 after 5 rejection tests &amp; v9 watchdog rollback), IWDG trial rollback, **5 OpenOCD/SWD power-cut checkpoints**, **2 flash fault injections**, and an **ESP32-S3 relay bench** passing **6 cold starts** + missing-heartbeat detection.
- Built a Windows desktop updater (`desktop_updater.py` / **`v0.3.0` release** with `BlackpillUpdater.exe` &amp; signed `v7` blank-board HEX), a multi-role offline signing station (`offline_station.py`, network-disabled container CI), 40/49-checkpoint boot simulations, and **80 passing host unit tests**.

### 3. 📊 [Embedded System Health Monitor (FreeRTOS &amp; Dual-MCU)](https://github.com/Rishabh-1803/Health-Monitoring-System-using-HAL)
> **STM32F411 + ESP32 · FreeRTOS · ESP-IDF · STM32Cube HAL · 460.8 kbps CRC-16 UART**
- Architected a deterministic 5-task FreeRTOS telemetry pipeline (`vTaskDelayUntil` at 10 Hz, queues, mutexes, event groups, runtime stack/heap watermarks) cross-ported between STM32Cube HAL and dual-core ESP-IDF.
- Integrated MPU6050 (`I²C`), INA219 (`I²C`), and DS18B20 (`1-Wire`) over a CRC-16 UART bridge to an interactive ESP32 web monitoring dashboard.

### 4. 💧 [IoT Water Monitoring &amp; Control System](https://github.com/Rishabh-1803/Water-Monitoring-System)
> **ESP32-S3 · C++ · 26-Endpoint REST API · Basic Auth / CSRF · MQTT · InfluxDB · SSIP Grant Prototype**
- Engineered 2,400+ lines of modular C++ firmware with forecast-aware irrigation control, 8-sample trimmed-mean digital ADC filtering, fail-safe latching cutoffs, NVS/LittleFS audit logs, OTA updates, and Telegram alerts.
- Secured the embedded 26-endpoint JSON HTTP API with HTTP Basic Auth, CSRF enforcement, and per-IP rate limiting.

### 5. 🐾 [Edge AI Wild Animal Detection &amp; Alert System](https://github.com/Rishabh-1803/Wild-Animal-Detection-for-mobile-application)
> **Raspberry Pi 4 · Python · OpenCV · YOLOv8 / MobileNet · CVMU Hackathon Finalist**
- Developed a Raspberry Pi 4 computer vision detection prototype with multithreaded capture, live alerts, and CSV event logging for a 24-hour hackathon finale.

---

# 🏆 Verified Certifications &amp; Highlights

- **Advanced Embedded Linux Development Specialization** (3 Courses: *Linux System Programming &amp; Buildroot*, *Linux Kernel Programming &amp; Yocto Project*, *Linux Embedded System Topics &amp; Projects*) — University of Colorado Boulder · Coursera (Dec 2026) · [Verify Credential](https://coursera.org/verify/specialization/5DLPSCZQT6H0)
- **VLSI Digital Design — Chip Design &amp; Verilog Programming** — Infosys Springboard
- **Embedded C Masterclass &amp; Embedded Systems Design** (8051, ARM Cortex-M4, PIC, NodeMCU) — Pantech Prolabs
- **SSIP Government Prototype Grant Recipient** (Govt. of Gujarat, LDCE SSIP Cell) — IoT Water Monitoring &amp; Smart Agriculture
- **CVMU Hackathon Finalist** · **ASIC RTL-to-GDSII Intern (eInfochips)** · **Technical Member, IETE**

---

# 📈 GitHub Statistics

<p align="center">

<img height="170"
src="https://raw.githubusercontent.com/Rishabh-1803/Rishabh-1803/stats-output/stats.svg"/>

<img height="170"
src="https://raw.githubusercontent.com/Rishabh-1803/Rishabh-1803/languages-output/languages.svg"/>

</p>

---

# 🔥 GitHub Streak

<p align="center">

<img src="https://streak-stats.demolab.com?user=Rishabh-1803&theme=tokyonight&hide_border=true"/>

</p>

---

# 🌐 Connect With Me

<p align="left">

<a href="https://www.linkedin.com/in/rishabh-shah-">
<img src="https://skillicons.dev/icons?i=linkedin" alt="LinkedIn"/>
</a>

<a href="mailto:rishabh180306@gmail.com">
<img src="https://skillicons.dev/icons?i=gmail" alt="Email"/>
</a>

</p>

---

<p align="center">

<img src="https://komarev.com/ghpvc/?username=Rishabh-1803&style=for-the-badge&color=0e75b6"/>

</p>

---

<p align="center">

> **"Building reliable systems from silicon to software."**

</p>

---

# 🐍 Contribution Snake

<p align="center">

<img src="https://raw.githubusercontent.com/Rishabh-1803/Rishabh-1803/snake-output/snake.svg" alt="Snake animation"/>

</p>
