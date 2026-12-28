# Mohamad Jafari Hombari

I build machine learning systems with PyTorch and low-level software with C and C++. My work spans computer vision, empirical model evaluation, signal processing, and embedded systems.

## Focus

I am interested in the intersection of machine learning research and practical implementation: evaluating models against meaningful baselines, understanding their failure modes, and deploying efficient software on resource-constrained hardware.

## Machine Learning and Computer Vision

- **BSc Thesis — Automatic Segmentation of the Glottic Opening Using Deep Learning-Based Methods** *(In progress, Isfahan University of Technology)*  
  Developing **AnatGlottis-Net**, a multi-task deep-learning approach for glottic-opening and vocal-fold segmentation, anatomical landmark localization, and glottal-contact estimation in laryngeal endoscopy. Evaluated existing methods on BAGLS/BAGLS-VF, verified video-disjoint data partitions (59,250 frame-mask pairs across 640 videos), and investigated segmentation failures, including false positives, missed and empty masks, and loss-gradient behavior. The research aims to improve robustness to variations in illumination, image quality, anatomy, and endoscope characteristics.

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
