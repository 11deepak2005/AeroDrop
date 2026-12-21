# AeroDrop — Vision-Guided Autonomous Aerial Medical Logistics System

An end-to-end computer vision and ground control system for autonomous aerial medical delivery, combining real-time landing-marker detection, optical guidance logic, and mission telemetry logging.

## Key Highlights
- **Landing-Marker Detection:** Trained a single-class **YOLO26n** detector and exported it to **ONNX Runtime (CUDA)**, achieving **99.5% mAP@50**, **99.98% precision**, and **100% recall** at 640×640 resolution with Non-Maximum Suppression.
- **Optical Guidance & HUD:** Designed a finite state machine (FSM) and heads-up display (HUD) computing Euclidean pixel alignment error, requiring a **5-frame consecutive visual lock within 60 px** across transit, approach, and terminal phases.
- **Ground Control Station:** Built a **Streamlit** dashboard featuring a 42-step delivery corridor simulation, offline drone video replay, and a **SQLite (WAL)** mission blackbox storing **1,068+ telemetry records** with CSV audit export.

## Tech Stack
- **Language:** Python
- **Computer Vision & Inference:** YOLO26n, ONNX Runtime (CUDA), OpenCV, NumPy
- **Interface & Storage:** Streamlit, SQLite (WAL)

## How to Run
```bash
git clone [https://github.com/11deepak2005/AeroDrop.git](https://github.com/11deepak2005/AeroDrop.git)
cd AeroDrop
pip install -r requirements.txt
streamlit run app.py
