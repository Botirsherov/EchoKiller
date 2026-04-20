# 🔇 EchoKiller: Adaptive FIR Echo Cancellation

**EchoKiller** is a high-performance Digital Signal Processing (DSP) tool designed to eliminate acoustic feedback. It features a Normalized Least Mean Squares (NLMS) adaptive filter that identifies and subtracts echoes in real-time.

This project was built for **BUILDCORED ORCAS — Day 16**, focusing on hardware-level concepts like FIR filter design, adaptive signal processing, and the "Least Mean Squares" gradient descent algorithm used in modern speakerphones.

---

## 🚀 Features

* **Adaptive Filtering:** A self-learning FIR filter that "tunes" itself to the room's acoustic profile as audio plays.
* **NLMS Algorithm:** Implements the Normalized LMS variant to ensure mathematical stability and prevent signal clipping or divergence.
* **Synthetic Generation:** Automatically generates frequency-modulated speech bursts and multi-tap echoes for instant testing.
* **Dual Visualization:** Displays before/after waveforms and a live bar chart of the learned "Impulse Response" (filter coefficients).
* **High-Fidelity I/O:** Supports standard `.wav` files with automatic mono-conversion and resampling to 16kHz.

---

## 🛠️ Requirements

1.  **Python 3.8+**
2.  **DSP Libraries:** ```bash
    pip install numpy matplotlib scipy soundfile sounddevice
    ```

---

## 📂 Usage

To start the cancellation process and visualize the results, run:

```bash
python main.py