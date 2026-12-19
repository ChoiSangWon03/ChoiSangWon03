<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/hero-light.png">
    <img alt="Choi Sang Won — Embedded Systems, FPGA / RTL, Robotics, and Software Engineering" src="assets/hero-light.png" width="100%">
  </picture>
</p>

<br>

## About

I build systems that connect hardware and software — spanning embedded firmware, digital logic, robotics, and desktop engineering tools. My work began on the manufacturing floor, turning repetitive workflows and visual checks into automated tools and measurable inspection jigs.

Across electronics, physical systems, AI integration, and software, I explore broadly by building working prototypes directly. Whatever the layer, the same engineering cycle guides my work: define constraints clearly, implement, measure against references, verify edge cases, and refine.

<br>

## Engineering Domains

### Embedded Systems &amp; Firmware
Real-time firmware and hardware-level control using **STM32**, **ATmega128A**, **ESP32**, and **Arduino** with C, FreeRTOS, timer interrupts, and DMA. Focus areas include multi-channel PWM actuation, peripheral interfacing (UART, SPI), and structured framing protocols with checksums, heartbeats, and command/ACK synchronization.

### FPGA &amp; Digital Systems
Digital design and hardware computing with **Verilog RTL**, **Basys 3 (Artix-7)**, **MicroBlaze V SoC**, and **Vivado / Vitis**. Covers fixed-point arithmetic (Q8.8), pipelined datapaths, static timing closure, UART host-to-FPGA communication, and cross-target equivalence studies across Python, C, and RTL.

### Robotics &amp; Physical AI
Integrated robotic platforms combining mobile drive systems, multi-servo manipulators, 2-link inverse kinematics, and actuator pulse limits. Includes real-hardware camera/vision pipelines (**ESP32-CAM**, **OpenCV**, **MediaPipe**, **YOLO**) alongside simulation-based reinforcement learning and command-guardrail experiments (**MuJoCo**).

### Artificial Intelligence
On-device neural network computation in hardware, computer-vision detection pipelines, and local LLM/RAG engineering tools (**Ollama**, **SQLite FTS5**). Also explores AI-assisted development workflows and structured multi-agent orchestration experiments.

### Software Engineering
Desktop applications, developer utilities, and local-first tools built with **Rust**, **C# / WPF (.NET 10)**, **Python (PySide6, Tkinter, FastAPI)**, **React**, **WebView2**, and **Electron**. Emphasizes process isolation, clean interfaces, automated unit/UI testing, and reproducible verification.

### Industrial Automation
Practical shopfloor engineering rooted in production-line needs: pre-assembly functional inspection jigs, current-threshold timing judgment, validated UDI/QR label-generation pipelines (**Selenium**, **ReportLab**), and scheduled operational utilities.

### Hardware &amp; Electronic Design
Prototype circuit integration, sensor/relay/servo interfacing, and power-rail wiring across breadboard and benchtop builds. Explores 4-layer PCB design workflows (**KiCad**) and offline verification tools for netlist intent and schematic-to-firmware pin contracts.

### Creative Technology
Exploratory work combining code and visual expression: generative mathematical graphics (HTML5 Canvas, WebGL), real-time 3D web experiences (**Three.js**), procedural audio, and interactive simulation and game prototypes.

<br>

## Industrial Experience

Prior manufacturing-floor experience shaped how I approach engineering problems:

- **Inspection Jigs &amp; Testing** — Built Arduino-based functional testers and current-threshold timing checks to replace subjective visual inspection with repeatable PASS/FAIL criteria.
- **Process &amp; Workflow Automation** — Developed Python tools to validate operator inputs, generate structured production labels, and automate scheduled floor operations.
- **Hardware / Software Problem Solving** — Translated practical production bottlenecks directly into maintainable tools and physical fixtures.

<sub>Company identifiers, internal processes, and production metrics are intentionally omitted.</sub>

<br>

## Engineering Philosophy

- **Explicit constraints** — Define valid ranges, hardware limits, and operating boundaries up front instead of relying on implicit defaults.
- **Measurable behavior** — Prefer testable criteria, reference comparisons, and concrete metrics over visual guesswork.
- **Hardware / software integration** — Treat mechanics, firmware, communication, and host software as one coherent system.
- **Evidence-based verification** — Separate what is implemented, what is tested, what is simulated, and what remains unverified.
- **Iterative improvement** — Build small working baselines, inspect real behavior, and tighten weak points step by step.
- **Failure-aware design** — Account for link drops, invalid frames, and boundary states so systems degrade or halt cleanly where required.

<br>

---

<p align="center">
  <sub>Choi Sang Won &mdash; Hardware, Embedded Systems &amp; Software Engineering</sub>
</p>
