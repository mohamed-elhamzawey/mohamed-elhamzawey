## Hi, I'm Mohamed 👋

**M.Sc. Automotive Engineering student at [Technische Hochschule Ingolstadt](https://www.thi.de)** (since March 2026)
B.Sc. Mechatronics Engineering (GPA 1.7)

I work where **perception, embedded systems and validation** meet: getting camera and
sensor data into a working vehicle function, and proving that it works. I am also interested in
**electrified powertrains and energy management**.

🔎 **Looking for:** Master's thesis, internship or Werkstudent position in
**ADAS / perception, sensor fusion, test & validation or systems engineering**
– Ingolstadt, Munich, Nuremberg.

---

### 🚗 Projects

| Project | What it is | Tech |
|---|---|---|
| [**Adaptive Headlights**](https://github.com/mohamed-elhamzawey/Adaptive_Headlights) | Camera-based glare-free high beam: detects vehicles and switches off matrix-LED slots. Team project – my part: software & systems engineering (requirements, architecture, tests, CI). | Python, YOLOv7-tiny, ONNX Runtime, OpenCV, Raspberry Pi 4, MAX7219/SPI, pytest |
| [**Freeze Desalination System**](https://github.com/mohamed-elhamzawey/Freeze_Desalination_System) | B.Sc. team project (Mansoura University): solar-powered freeze desalination prototype. My part: Arduino control software and systems engineering – requirements, architecture, trade studies, FMEA, and a software-in-the-loop test bench that runs the real firmware against a tank model (found an overflow and a hang in the original logic, fixed in v2). | C++/Arduino, state machines, SIL testing, FMEA, Python |
| [**In-Cabin Occupant Monitoring**](https://github.com/mohamed-elhamzawey/in-cabin-occupant-monitoring) | M.Sc. team project (THI): driver posture detection, camera-based weight estimation and camera + seat load-cell sensor fusion. My part: the evaluation framework – ground-truth annotation tool, multi-video evaluation with raw vs. masked scoring (recall 0.87, masked precision 0.59 / F1 0.71 on 10 videos, 20k frames) – and contributions to the sensor fusion. | Python, pandas, YOLO11-pose, MediaPipe, OpenCV, pytest |
| [**CAN Bus Validation**](https://github.com/mohamed-elhamzawey/can-bus-validation) | Solo project: virtual EV CAN network (VCU, BMS, light control) defined in a DBC file, with alive counter and CRC-8 like real ECUs. Traffic recorded as a Vector ASC trace and checked automatically against 7 requirements (cycle time, timeout, counter, checksum, value ranges, function). 7 fault injection test cases, all detected – the first run exposed a gap in my own checker (a permanently silent ECU went unnoticed), now fixed and covered by CI. | Python, python-can, cantools, DBC, Vector ASC, pytest, GitHub Actions |
| [**EV Energy Management Strategies**](https://github.com/mohamed-elhamzawey/ev-energy-management-strategies) | My review paper on EV/HEV energy management, backed by my own simulation: rule-based, fuzzy logic, ECMS, adaptive ECMS, Dynamic Programming and Q-learning compared on the NEDC, with a MATLAB/Simulink model cross-validated against the Python version (results agree within 0.01 %). Adaptive ECMS came within 1.4 % of the DP optimum without knowing the route; rule-based used ~11 % more fuel. | Python, MATLAB/Simulink, optimal control, fuzzy logic, reinforcement learning |

### 🛠️ Skills

- **Perception & ML:** computer vision, image processing, object detection (YOLO), MediaPipe, model export to ONNX
- **Embedded & vehicle networks:** CAN (DBC files, trace analysis, alive counter / CRC E2E protection), Raspberry Pi, SPI peripherals, camera integration
- **Test & validation:** requirement-based testing, software-in-the-loop, fault injection, evaluation metrics (precision, recall), test automation (pytest, GitHub Actions)
- **Systems engineering:** requirements, architecture, trade studies, FMEA, traceability
- **Powertrain & control:** EV/HEV energy management, optimal control (DP, ECMS), fuzzy logic, reinforcement learning
- **Tools:** Python, MATLAB/Simulink, OpenCV, Git, Linux, LaTeX

### 📫 Contact

✉️ moe1308@thi.de
