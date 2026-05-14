# Knee Goniometer

A wearable knee goniometer that measures and analyzes knee joint angles during gait. The device uses a potentiometer attached to the knee, sampled by an Arduino microcontroller, transmitted wirelessly via Bluetooth, and analyzed in Python to compare a patient's gait cycle against clinical reference ranges.

## Project Overview

The system has three main components:

1. **Hardware** — A 3D-printed mechanical bracket holding a rotary potentiometer aligned with the knee joint axis.
2. **Firmware** — An Arduino sketch that samples the potentiometer at 30 Hz, applies a low-pass IIR filter, converts the digital value to an angle (via a linear calibration), and streams the result over Bluetooth.
3. **Software** — Two Python scripts: one to calibrate the sensor, and one to visualize and phase-classify a recorded gait cycle.

---

## Repository Structure

```
Goniometer_knee/
├── 3D structure/
│   ├── Part1.STL              # 3D-printable bracket — part 1
│   ├── Part2.STL              # 3D-printable bracket — part 2
│   ├── 3D.2.png               # Render of the assembled structure
│   └── structHoles.png        # Annotated view showing mounting holes
│
├── Code/
│   ├── Arduino/
│   │   └── final_code/
│   │       └── final_code.ino # Arduino firmware
│   └── Python/
│       ├── calibration.py     # Linear regression calibration script
│       ├── calibration.txt    # Calibration data (ADC value → angle pairs)
│       ├── post_analysis.py   # Gait cycle phase analysis & plotting script
│       └── post_analysis.txt  # Recorded gait data (angle samples, cycle-delimited)
│
├── Presentation/
│   ├── Final presentation (demo).pptx
│   └── Final presentation (demo).pdf
│
├── Videos/
│   └── finalvideo.mp4         # Demo video of the device in use
│
└── report_team4.pdf           # Full technical report
```

---

## Hardware

The mechanical structure is 3D-printed in two parts (see `3D structure/`). A rotary potentiometer is fixed to the bracket so that its shaft rotates with the knee joint. The assembly is strapped to the patient's leg with the potentiometer axis aligned with the lateral femoral condyle.

**Electronics:**
- Arduino (Uno or compatible)
- Rotary potentiometer connected to analog pin **A3**
- HC-05 (or compatible) Bluetooth module on software serial pins **10 / 11**

---

## Firmware — `Code/Arduino/final_code/final_code.ino`

| Parameter | Value |
|---|---|
| Sampling frequency | 30 Hz |
| Averaging window | 20 samples per interrupt |
| Filter | 1st-order IIR low-pass |
| Output | Angle in degrees, sent over Bluetooth at 9600 baud |

The interrupt-driven sampling routine:
1. Reads the potentiometer 20 times and averages the results.
2. Applies a discrete-time low-pass filter: `yn = -0.023·yn1 + 0.512·xn + 0.512·xn1`
3. Converts the filtered ADC value to degrees: `angle = 0.417·yn − 30.275`
4. Sends the angle string over the Bluetooth serial link.

---

## Python Scripts — `Code/Python/`

### Calibration — `calibration.py`

Fits a linear regression model between raw ADC readings and known reference angles.

**Input:** `calibration.txt` — two-column space-separated file:

```
<ADC value>  <angle in degrees>
73  0
180 45
289 90
```

**Output:** Prints the regression coefficient and intercept to the console, and displays a scatter plot with the fitted line. The resulting coefficient and intercept are then hard-coded into the Arduino firmware.

**Dependencies:** `numpy`, `scikit-learn`, `matplotlib`

```bash
python calibration.py
```

---

### Post-Analysis — `post_analysis.py`

Loads one or more recorded gait cycles, classifies each sample into one of five biomechanical phases, and overlays the result on a clinical reference corridor.

**Input:** `post_analysis.txt` — single-column file of knee angles (degrees) with cycles separated by the keyword `new`:

```
new
32
36
...
new
28
...
```

**Gait phases detected:**

| Phase | Gait cycle (%) | Description |
|---|---|---|
| 1 | 0 – 15 % | Loading response (angle increasing) |
| 2 | 15 – 41 % | Mid-stance (angle decreasing) |
| 3 | 41 – 60 % | Terminal stance / pre-swing (angle increasing) |
| 4 | 60 – 75 % | Initial swing (deceleration) |
| 5 | 75 – 100 % | Terminal swing |

The script plots each phase in a distinct color and shades the clinical reference corridor (interpolated from published normative data) for direct comparison.

**Dependencies:** `numpy`, `scipy`, `matplotlib`

```bash
python post_analysis.py
```

---

## Workflow

```
1. Print & assemble the 3D bracket
2. Flash final_code.ino to the Arduino
3. Collect calibration data → run calibration.py → update coefficients in firmware
4. Strap device to patient, pair Bluetooth, record angle stream to post_analysis.txt
5. Run post_analysis.py to visualize and compare against the reference gait corridor
```

---

## Dependencies

| Environment | Packages |
|---|---|
| Arduino IDE | `TimerOne`, `SoftwareSerial` (built-in) |
| Python 3 | `numpy`, `scipy`, `scikit-learn`, `matplotlib` |

Install Python dependencies:

```bash
pip install numpy scipy scikit-learn matplotlib
```
