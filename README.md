# RF & Modulation Lab Simulator

An interactive, browser-based **Communication Systems** lab that simulates analog (**AM, FM**) and digital (**ASK, FSK, PSK**) modulation schemes in real time with dynamic frequency spectrum visualization.

## Features
- Real-time animated waveforms for **AM, FM, ASK, FSK, and PSK**
- Live controls for **Carrier Frequency (`fc`)**, **Message Frequency (`fm`)**, and **Modulation / Deviation Index (`m` / `β`)**
- Automatic **AM Over-Modulation alert** (`m > 1.0`) with visual distortion highlight
- Custom **8-bit binary stream** input for digital keying modes
- Live **Frequency Spectrum** (Carrier, LSB, USB sidebands) and estimated bandwidth readout

## Tech Stack
- HTML5 Canvas, Tailwind CSS, Vanilla JavaScript

## How to Run
Open `index.html` in any modern web browser, or deploy directly using **GitHub Pages**.
