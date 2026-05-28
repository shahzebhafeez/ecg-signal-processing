# ECG Signal Filtering & Feature Extraction Dashboard

A comprehensive biomedical signal processing system designed to filter real-time electrocardiogram (ECG) data, remove noise/interference, and detect cardiac features (such as QRS complexes) to compute heart rate metrics.

## Project Structure
- **`matlab/`**:
  - `dashboard.m`: MATLAB App Designer implementation of the live telemetry and filtering GUI.
  - `filter_design.m`: Design scripts for high-pass, low-pass, and notch digital IIR/FIR filters.
  - `filter_analysis.m`: Visual analysis of frequency response, impulse response, and poles/zeros.
  - `ecg_printout.m`: Scripts to format and generate printable diagnostic ECG reports.
  - `ecg.mat`: Sample raw clinical ECG data.
- **`arduino/`**:
  - `DSP_project.ino`: Arduino firmware for microcontroller-level sensor parsing and preprocessing.

## Key Features
- **Noise Filtering**: Removes baseline wander, powerline interference (50/60 Hz notch), and high-frequency EMG noise.
- **QRS Detection**: Implements the Pan-Tompkins algorithm for accurate R-peak detection.
- **Heart Rate Analysis**: Computes real-time Heart Rate (BPM) and tracks RR interval variability.
- **Telemetry UI**: Interactive dashboard built in MATLAB App Designer for live signal visualization.
