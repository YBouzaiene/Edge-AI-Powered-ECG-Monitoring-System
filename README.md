# Edge AI-Powered ECG Monitoring System

A real-time, portable ECG monitoring solution built on **Edge AI**. The system acquires an ECG signal, filters it on a dedicated DSP board, classifies heartbeats with an on-device CNN, and displays the results on a 7" touchscreen driven by a Raspberry Pi 5.

> Academic project in embedded systems and artificial intelligence (C/C++, Python), ENSI Tunisia, class of 2025.

**Video demo:** [Google Drive](https://drive.google.com/drive/folders/1yti6jyNpjtF1IYLHnfJoG0vB7w5mRzdy?usp=drive_link)

---

## Overview

Cardiovascular monitoring often relies on bulky equipment or cloud processing. This project brings the analysis to the edge. The system:

- acquires the ECG signal with an **AD8232** module and electrodes,
- filters it in real time on a **DSP board** (embedded C/C++),
- detects QRS complexes and rhythm anomalies,
- classifies each heartbeat with a **CNN** running locally,
- displays the live signal and health indicators on a **7" touchscreen**.

## Key Features

- Real-time signal acquisition and processing
- Noise filtering with IIR filters
- QRS complex detection, heart rate and RR interval computation
- On-device inference (no cloud dependency)
- Live visualization of raw and filtered signals with classification probabilities
- SPI communication between the DSP board and the Raspberry Pi
- Offline data storage (SQLite)

## System Architecture

    [AD8232 ECG Sensor] --analog--> [DSP Board] --SPI--> [Raspberry Pi 5] --HDMI--> [7" Touchscreen]

| Stage | Role |
|---|---|
| AD8232 + electrodes | Analog ECG acquisition |
| DSP board (Shanon Technologies) | Real-time filtering in optimized embedded C/C++ |
| Raspberry Pi 5 | SPI reception, CNN inference, storage, user interface |
| 7" touchscreen (Luckfox v1.1) | Live display of signal and results |

## Dashboard

The interface shows the raw and filtered ECG side by side, with heart rate, RR interval, model status and per-class probabilities.

![ECG monitoring dashboard](docs/images/dashboard.png)

## AI Model

- **Type:** 1D Convolutional Neural Network (CNN)
- **Training data:** MIT-BIH Arrhythmia Database
- **Task:** heartbeat classification and arrhythmia detection
- **Classes:** Normal, Ventricular ectopic, Supraventricular ectopic, Fusion, Unknown / Noise

![CNN architecture](docs/images/cnn-architecture.png)

The network stacks three Conv1D blocks (64, 128 and 256 filters), each followed by Batch Normalization, ReLU, MaxPooling and Dropout, then Flatten, a Dense layer with L2 regularization (0.001) and a Softmax output.

## Requirements

**Hardware:** Raspberry Pi 5 (Raspberry Pi OS 64-bit), 7" HD touchscreen (Luckfox v1.1), DSP board by Shanon Technologies, AD8232 module and electrodes.

**Software** (see `requirements.txt`): numpy 1.26.4, scipy 1.13.0, matplotlib 3.8.4, pyqt5 5.15.10, spidev 3.6, joblib 1.4.2.

## Installation

    git clone https://github.com/YBouzaiene/Edge-AI-Powered-ECG-Monitoring-System.git
    cd Edge-AI-Powered-ECG-Monitoring-System
    pip install -r requirements.txt
    cd spi_comm/ && make && cd ..
    python3 main.py

## Project Structure

    SDW/                 Embedded / signal-processing resources
    model_ai/            Trained CNN model
    static/              Front-end assets
    templates/           Interface templates
    ecg_filterning.cpp   Real-time ECG filtering (C++)
    db_table.py          Database schema
    main.py              Application entry point
    Commands.txt         Useful commands
    requirements.txt     Python dependencies
    docs/images/         README images

## Project Presentation

Project presentation at ENSI with the team.

![Project presentation](docs/images/presentation.png)

## Team

- Saifeddine Brahmi
- Yassine Bouzaiene
- Taher Bouhlel

**Supervisor:** Mme Chiraz Zribi, ENSI Tunisia (class of 2025)

## License

This project is licensed under the MIT License.