# Mohamad Jafari

I build machine learning systems in PyTorch and low-level software in C and C++. My work spans computer vision, empirical model evaluation, signal processing, and embedded firmware for resource-constrained hardware.

## Focus

Most of my work sits between research models and running hardware. On the modeling side, that means testing methods against simple baselines before trusting headline metrics. On the systems side, it means C and C++ for microcontrollers and Python tooling for edge Linux devices.

## Research and Computer Vision

- **BSc Thesis (In progress, Isfahan University of Technology)**: *Automatic Segmentation of the Glottic Opening Using Deep Learning-Based Methods.* Designed and implemented **AnatGlottis-Net**, a multi-task architecture for glottic-opening and vocal-fold segmentation, anatomical landmark localization, and glottal contact estimation. Reproduced and evaluated `GlottisNetV2` and `S3AR U-Net` on BAGLS (59,250 annotated frames, 640 videos) with video-disjoint BAGLS-VF splits, ran segmentation error analysis and controlled ablations on small openings and false positives, and set up deterministic PyTorch GPU training with verified checkpoint recovery on Linux (full-partition training and final held-out evaluation pending).
- [celldisect-baseline-audit](https://github.com/Kebabist/celldisect-baseline-audit): Independent technical and baseline audit of the CellDISECT preprint (`celldisect==0.1.7`). Re-runs an adapted version of the official CellDISECT perturbation-prediction tutorial on Norman K562 CRISPRa data with GenePT embeddings, evaluating outputs against four baselines (`B0`–`B3`; `B3` applies to gene pairs only). Separately, it runs an adapted single-contrast counterfactual execution check on Kang PBMC data using `B0` only. Documents upstream code behavior, split overlap, data checks, and CPU PyTorch CI; it is not a full reproduction or validation of the study.
- [Binary-Action-Recognition-with-UCF101-Dataset](https://github.com/Kebabist/Binary-Action-Recognition-with-UCF101-Dataset): Individually developed coursework project (CI-LAB, Fall 2025, IUT) implementing video action recognition on a five-class subset of UCF101 with PyTorch, OpenCV, frame sampling, a 2D CNN, and temporal mean pooling.

## Edge AI, Signal Processing, and Embedded Systems

- [Vocalis](https://github.com/Kebabist/Vocalis): Offline voice command recognition using Edge Impulse quantized (`int8`) models and the EON Compiler, with ESP32 firmware (FreeRTOS, I2S), a portable C++ inference library, and a Flask audio-upload interface.
- [CortexTrace](https://github.com/Kebabist/CortexTrace): 32-channel EEG file-playback viewer and DSP analyzer built with PySide6, pyqtgraph, NumPy, and SciPy, with ring-buffered replay, Butterworth and notch filtering, spectrograms, and desktop/Raspberry Pi profiles.
- [Smart-Attendance-system](https://github.com/Kebabist/Smart-Attendance-system): ESP32 attendance and occupancy system using LoRa and Wi-Fi messaging, RFID scanning, ultrasonic people counting, OTA updates, and a Flask/SQLite dashboard.
- [Attendance-Monitor](https://github.com/Kebabist/Attendance-Monitor): ATmega32 attendance logger in AVR C (Proteus simulation) with a custom KS0108 graphical LCD driver, EEPROM storage, and sensor interfacing.

Other public repositories include a Python GPS-navigation prototype ([Embedded-GPS-tracker](https://github.com/Kebabist/Embedded-GPS-tracker)), a simulated HPC job-queue dashboard ([Nexus-HPC](https://github.com/Kebabist/Nexus-HPC)), and an educational SQL Server schema ([Stupify](https://github.com/Kebabist/Stupify)).

## Technologies

Technologies used across my public projects, with current areas of exploration listed separately.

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

Interested in graduate research opportunities and collaborations in machine learning, computer vision, and embedded AI.
