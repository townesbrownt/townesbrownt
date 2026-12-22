### Hi, I'm Townes 

Electrical engineering graduate (B.S., Texas State University, Dec. 2026), concentration in Micro and Nano Devices, minor in Applied Mathematics. I like work that crosses hardware and software: embedded firmware, digital design and verification, and test data.

**Projects**

| Project | What it is | Stack |
| --- | --- | --- |
| [Foundation Monitoring System](https://github.com/townesbrownt/foundation-monitoring-system) | Senior design (sponsored, under NDA): foundation-movement monitor, 1 mm target; I built the ground-truth test platform and data processing | ESP32, Python, MQTT, Fusion 360 |
| [SystemVerilog Processing Engine](https://github.com/townesbrownt/systemverilog-processing-engine) | Bus-based processor with integer and 4×4 matrix ALUs; v1→v3 rewrite: 0 latches, 44/44 self-checking tests, ~27→48 MHz on Artix-7 | SystemVerilog, Vivado, Verilator, Python |
| [Sensor Analysis Dashboard](https://github.com/townesbrownt/sensor-analysis-dashboard) | Streamlit workbench for long sensor logs: drift, reference tracking with held-out MAE/RMSE, raw vs filtered, publication export | Python, Streamlit, pandas, Plotly |
| [8-Bit CMOS Ripple Carry Adder](https://github.com/townesbrownt/cmos-8bit-ripple-carry-adder) | Team project: transistor-level design and Microwind layout at 1 V; 9.10 ns post-layout carry-out | LTspice, Microwind, CMOS |
| [RF Drone Sentinel](https://github.com/townesbrownt/rf-drone-sentinel) | Receive-only detector for ExpressLRS drone links in the 902–928 MHz band: polyphase channelizer + CFAR, packet-clock tracker (39/40 drone scenes, 99.4% precision, 0 false alerts in 620 s, simulated); FPGA channelizer bit-exact with its Python model, 106 MHz on Artix-7 (post-route estimate); [live demo](https://townesbrownt.github.io/rf-drone-sentinel/) | SystemVerilog, Vivado, cocotb, Python, NumPy, DSP, scikit-learn |
| [GNSS Interference Hunter](https://github.com/townesbrownt/gnss-interference-hunter) | Detects GPS jamming and spoofing in public ADS-B data over 4 regions and publishes a [daily map](https://townesbrownt.github.io/gnss-interference-hunter/); hotspots match gpsjam.org (rank correlation 0.64–0.69); jammers located to 4.7–9.6 km median error in synthetic tests with several jammers at once | Python, DuckDB, Parquet, H3, SciPy, MapLibre, GitHub Actions |
| [Sunshine Mail](https://github.com/townesbrownt/sunshine-mail) | Wi-Fi touchscreen mailbox: ESP32 firmware, servo flag, verified-TLS cloud backend, 33 automated tests | C++, ESP32, PlatformIO, JavaScript, Cloudflare Workers |
| [PoolMon](https://github.com/townesbrownt/poolmon) | ESP8266 pool monitor: ultrasonic water level with field calibration, temperature, weather, pump flow; HTTPS posting with offline cache | C++, ESP8266, Arduino |

**Tools:** Python · C/C++ (bare-metal ARM Cortex-A9, ESP32) · SystemVerilog · DSP (polyphase filter banks, CFAR) · Vivado / Vitis · LTspice · Microwind · Fusion 360 · oscilloscopes, DMMs, function generators

📄 [Resume](https://townesbrownt.github.io/Townes-Brown-Tomas-Resume.pdf) · 🌐 [townesbrownt.github.io](https://townesbrownt.github.io) · 💼 [LinkedIn](https://www.linkedin.com/in/townes-brown-tomas/)
