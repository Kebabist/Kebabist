# Mohamad Jafari Hombari

I build machine learning systems in PyTorch and low-level software in C and C++, spanning computer vision, empirical evaluation, signal processing, and embedded firmware.

## Focus

My work sits between research modeling and practical implementation: testing methods against simple baselines, inspecting failure modes, and writing efficient software for resource-constrained hardware.

## Machine Learning and Computer Vision

- **BSc Thesis: Automatic Segmentation of the Glottic Opening Using Deep Learning-Based Methods** *(In progress, Isfahan University of Technology)*

  Designing and implementing **AnatGlottis-Net**, a single-frame multi-task architecture for glottic-opening and vocal-fold segmentation, anatomical landmark localization, and glottal-contact estimation in laryngeal endoscopy. Reproduced `GlottisNetV2` and `S3AR U-Net` on the official BAGLS split, developed video-disjoint BAGLS-VF splits, and investigated segmentation failures (false positives, missed and empty masks, and loss-gradient behavior) across controlled ablations. Completed an eight-epoch full-partition PyTorch training run with checkpoint recovery and a locked held-out evaluation pass on Linux.

- [**CellDISECT Baseline Audit**](https://github.com/Kebabist/celldisect-baseline-audit)

  Independent technical and benchmarking audit of the released CellDISECT (`celldisect==0.1.7`) workflow. Re-ran an adapted perturbation-prediction tutorial on Norman K562 CRISPRa data using GenePT embeddings, comparing predictions against four baselines (`B0`–`B3`; `B3` for gene pairs only). Also performed a separate single-contrast counterfactual execution check on Kang PBMC data using `B0`. Examined implementation behavior, perturbation-split overlap, evaluation, and reproducibility limitations. This is an audit, not a full reproduction or model validation.

- [**UCF101 Video Action Recognition**](https://github.com/Kebabist/Binary-Action-Recognition-with-UCF101-Dataset)

  Implemented a video-classification pipeline as an individual CI-LAB coursework project (Fall 2025, IUT), using a five-class UCF101 subset, PyTorch, OpenCV frame sampling, a 2D CNN, and temporal mean pooling.

## Edge AI, Signal Processing, and Embedded Systems

- [**Vocalis**](https://github.com/Kebabist/Vocalis)

  Offline voice-command recognition using INT8-quantized Edge Impulse models and the EON Compiler. Includes ESP32 firmware built with FreeRTOS and I2S, a portable C++ inference library, and a Flask audio-upload interface.

- [**CortexTrace**](https://github.com/Kebabist/CortexTrace)

  32-channel EEG file-playback viewer and signal-processing tool built with PySide6, pyqtgraph, NumPy, and SciPy. Features ring-buffered replay, Butterworth and notch filtering, spectrograms, and desktop/Raspberry Pi profiles.

- [**Smart Attendance System**](https://github.com/Kebabist/Smart-Attendance-system)

  ESP32-based attendance and occupancy system combining LoRa and Wi-Fi messaging, RFID scanning, ultrasonic people counting, OTA updates, and a Flask/SQLite dashboard.

## Software Engineering

- [**Open Loan Calculator**](https://github.com/Kebabist/open-loan-calculator)

  Zero-dependency TypeScript core for Iranian banking loan calculations, using 36-decimal `BigInt` fixed-point arithmetic. Supports Solar Hijri (Jalali) calendar rules, Persian and Arabic-Indic digit validation, dual ESM/CJS builds, parity and smoke tests, and an optional React interface with RTL/LTR support.

- [**Academiq**](https://github.com/Kebabist/academiq)

  Local-first Python and SQLite workspace for tracking graduate and PhD outreach, scholarships, internships, and application deadlines, with CI checks and Tailwind CSS styling.

## Technologies

Technologies used across my projects and thesis work.

- **Languages:** Python, C, C++, TypeScript, SQL, Bash
- **Machine Learning:** PyTorch, scikit-learn, OpenCV, NumPy, pandas, Scanpy, AnnData, scvi-tools
- **Signal Processing and Visualization:** SciPy, PySide6, pyqtgraph, Qt Widgets
- **Embedded Systems:** ESP32, AVR (ATmega32), Arduino, FreeRTOS, Raspberry Pi, LoRa, Edge Impulse
- **Backend and Tools:** Flask, SQLite, Microsoft SQL Server (T-SQL), Linux, Git, GitHub Actions, pytest, Proteus

**Currently exploring:** hardware-aware model optimization, on-device computer vision, and autonomous robotics.

## Contact

- **Email:** [kebabist@proton.me](mailto:kebabist@proton.me)
- **LinkedIn:** [linkedin.com/in/kebabist](https://linkedin.com/in/kebabist)
- **GitLab:** [gitlab.com/Kebabist](https://gitlab.com/Kebabist)

Interested in graduate research opportunities and software or embedded engineering roles involving machine learning, computer vision, and embedded AI.
