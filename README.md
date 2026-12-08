# Minsu Kim (김민수)

**Robotics S/W Engineer** — Bridging physical field constraints and real-time autonomous control.  
*현장의 물리적 변수와 센서 노이즈를 수치로 규명해 코드로 해결하는 로봇 S/W 개발자입니다.*

[Portfolio](https://kimminsu0519.github.io/portfolio/) · [Resume](https://kimminsu0519.github.io/resume/) · [Email](mailto:ajferhcz153@gmail.com)

---

### Core Engineering Focus

| Domain | Stack & Capabilities |
| :--- | :--- |
| **Autonomy & Real-Time Control** | `ROS 2 (Jazzy / Humble)`, `C++17`, `Nav2`, `EKF Sensor Fusion`, `50Hz PID Control`, `A* Path Planning`, `Gazebo Harmonic` |
| **Edge AI & Multimodal HRI** | `Python`, `OpenCV`, `YOLOv8`, `Hailo-8 NPU Quantization`, `MediaPipe`, `LLM Intent Routing`, `Docker` |
| **Field Deployment & Systems** | `Linux (Ubuntu)`, `AMR Fleet Commissioning`, `2D/Safety LiDAR (SICK nanoScan3)`, `WebSocket FMS`, `Git` |

---

### Featured Systems

#### 1. [LSM Bot](https://github.com/kimminsu0519/LSM_Bot) — Smart Logistics AMR & FMS Integrated Control *(2026.09 – 2026.11)*
*Gazebo 스마트 물류 환경에서 C++17 온보드 실시간 제어 코어와 Python 웹 관제(FMS)를 통합한 자율주행 시스템*
- **Wheel-Slip Localization**: 6-axis Gyro EKF sensor fusion reduced position error by **91.6%** and heading error by **86.4%**.
- **C++17 Real-Time Core**: Ported Python prototype to C++17 (**39–108x faster**, **-71.5% memory**) and improved 50Hz PID docking accuracy from **29.3 cm → 1.9–3.4 cm**.
- **FSM & Fleet Management**: 206-node A* shortest-path dispatching and WebSocket FMS completed full **28.14 m** logistics cycle.

#### 2. [LIBO](https://github.com/kimminsu0519/ros-repo-1) — Autonomous Bookstore Assistant Robot *(2025.07 – 2025.08)*
*실물 자율주행 로봇 기반 ROS 2 멀티모달 HRI(제스처·음성·LLM) 도서 탐색·안내 시스템*
- **Gesture Stabilization**: MediaPipe 5-Frame consensus filter and 20-step linear deceleration eliminated false triggers and abrupt stops.
- **Latency Optimization**: Isolated 4 MB UDP video buffer (**30 fps**) and added WakeWord + RMS silence detection, cutting voice response latency by **90%** (**15 s → 1.5 s**).
- **Distributed ROS 2 + LLM**: Defined custom `.msg`/`.srv` interfaces and GPT-3.5 9-class intent routing for asynchronous mode switching.

#### 3. AutoSavior — IoT-Linked Autonomous Fire-Suppression Robot *(2024.04 – 2024.11)*
*CCTV 관제 연동 자율주행 이동 및 엣지 NPU 기반 화염 정밀 조준·진압 로봇 (졸업작품 · 특허 출원)*
- **Vision Pipeline**: 2x augmented dataset (1,600 images) YOLOv8n training achieved **mAP@50 0.926** and **Recall 0.927**.
- **Edge NPU Deployment**: Built Hailo-8 quantization and Raspberry Pi 5 deployment pipeline (**3.8 ms/img** verified inference).
- **Outcomes**: **Bronze Award** (Hanium ICT Mentoring), **Patent Application** (`10-2024-0173244`), B.S. Thesis (29p).

---

### Field Experience & Credentials

- **NextDNA Inc. (`(주)넥스트디앤에이`)** — *Field Engineer Intern (2021.12 – 2022.09)*  
  Commissioned **79-unit production AMR fleet**; resolved 50 m symmetric-corridor LiDAR localization drift via asymmetric reflector placement; tuned SICK nanoScan3 safety fields with **20 ms** latency compensation.
- **Incheon National University** — *B.S. in Information & Telecommunication Engineering (Honors, GPA 3.82 / 4.50)*  
  Key coursework: Operating Systems, Computer Architecture, Probability Theory, Signals & Systems, Data Communications.
- **Awards & Certifications**: `2025 WCRC AI Autonomous Robot — Silver Award (2nd, Team PM)` · `2024 Hanium ICT Mentoring — Bronze Award` · `Patent Pending (10-2024-0173244)` · `Engineer Information Processing (정보처리기사)` · `OPIc IM1`
