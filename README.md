# Mohamad Jafari Hombari

I build machine learning systems in PyTorch and low-level software in C and C++. My work spans computer vision, empirical model evaluation, signal processing, and embedded firmware for resource-constrained hardware.

## Focus

Most of my work sits between research models and running hardware. On the modeling side, that means testing methods against simple baselines before trusting headline metrics. On the systems side, it means C and C++ for microcontrollers and Python tooling for edge Linux devices.

## Machine Learning and Computer Vision

- **BSc Thesis (In progress, Isfahan University of Technology):** *Automatic Segmentation of the Glottic Opening Using Deep Learning-Based Methods.* Designed and implemented **AnatGlottis-Net**, a single-frame multi-task architecture for glottic-opening and vocal-fold segmentation, anatomical landmark localization, and glottal contact estimation. Reproduced `GlottisNetV2` and `S3AR U-Net` on the official BAGLS split, developed video-disjoint BAGLS-VF splits, and conducted error analysis and controlled ablations. Completed an eight-epoch full-partition PyTorch training run with checkpoint recovery and a locked held-out evaluation pass on Linux.
- [celldisect-baseline-audit](https://github.com/Kebabist/celldisect-baseline-audit): Independent technical and baseline audit of the CellDISECT preprint (`celldisect==0.1.7`), not a full reproduction or validation. Re-runs an adapted official perturbation-prediction tutorial on Norman K562 CRISPRa data with GenePT embeddings against four baselines (`B0`–`B3`; `B3` applies to gene pairs only), plus a separate adapted single-contrast counterfactual execution check on Kang PBMC data (`B0` only). Documents upstream behavior, split overlap, data checks, and CPU PyTorch CI.
- [Binary-Action-Recognition-with-UCF101-Dataset](https://github.com/Kebabist/Binary-Action-Recognition-with-UCF101-Dataset): Individually developed coursework project (CI-LAB, Fall 2025, IUT) for video action recognition on a five-class UCF101 subset using PyTorch, OpenCV, frame sampling, a 2D CNN, and temporal mean pooling.

## Edge AI, Signal Processing, and Embedded Systems

- [Vocalis](https://github.com/Kebabist/Vocalis): Offline voice command recognition with quantized (`int8`) Edge Impulse models and the EON Compiler, ESP32 firmware (FreeRTOS, I2S), a portable C++ inference library, and a Flask audio-upload interface.
- [CortexTrace](https://github.com/Kebabist/CortexTrace): 32-channel EEG file-playback viewer and DSP analyzer in PySide6, pyqtgraph, NumPy, and SciPy, with ring-buffered replay, Butterworth and notch filtering, spectrograms, and desktop/Raspberry Pi profiles.
- [Smart-Attendance-system](https://github.com/Kebabist/Smart-Attendance-system): ESP32 attendance and occupancy system combining LoRa and Wi-Fi messaging, RFID scanning, ultrasonic people counting, OTA updates, and a Flask/SQLite dashboard.

## Software Engineering

- [open-loan-calculator](https://github.com/Kebabist/open-loan-calculator): Zero-dependency TypeScript core using 36-decimal `BigInt` fixed-point arithmetic for Iranian banking loan calculations, Solar Hijri (Jalali) calendar rules, Persian and Arabic-Indic digit validation, dual ESM/CJS builds, parity and smoke tests, and an optional React UI with RTL/LTR support.

## Technologies

Technologies used across my public projects and thesis work, with current areas of exploration listed separately.

- **Languages:** C, C++, Python, SQL, Bash
- **ML and vision:** PyTorch, OpenCV, scikit-learn, NumPy, Edge Impulse (`int8` inference)
- **Signal processing and UI:** SciPy, PySide6, pyqtgraph, Qt (C++ Widgets)
- **Embedded and IoT:** ESP32, AVR (ATmega32), Arduino, FreeRTOS, Raspberry Pi, LoRa, Proteus
- **Data, backend, and tooling:** Flask, SQLite, Microsoft SQL Server (T-SQL), Docker, Linux, Git, GitHub Actions, `pytest`
- **Exploring:** hardware-aware model optimization, on-device computer vision, and autonomous robotics

## Contact

- Email: [kebabist@proton.me](mailto:kebabist@proton.me)
- LinkedIn: [linkedin.com/in/kebabist](https://linkedin.com/in/kebabist)
- GitLab: [gitlab.com/Kebabist](https://gitlab.com/Kebabist)

Interested in graduate research opportunities and software or embedded engineering roles in machine learning, computer vision, and embedded AI.
