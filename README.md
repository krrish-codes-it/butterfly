# 🦋 Butterfly — Neon Heart Tunnel

A hypnotic procedural creative-coding artwork featuring expanding concentric rings of flapping neon-pink butterflies tracing parametric hearts that morph into butterfly silhouettes in an infinite hypnotic tunnel.

[![GitHub Repo](https://img.shields.io/badge/GitHub-butterfly-181717?style=for-the-badge&logo=github)](https://github.com/krrish-codes-it/butterfly)
[![Python Pygame](https://img.shields.io/badge/Python-Pygame-6ee787?style=for-the-badge&logo=python&logoColor=white)](python/butterfly_tunnel.py)
[![HTML5 Canvas](https://img.shields.io/badge/Web-HTML5%20Canvas-ff2a85?style=for-the-badge&logo=html5&logoColor=white)](index.html)

<br/>

<div align="center">
  <img src="preview.png" alt="Butterfly Heart Tunnel Preview" width="380" style="border-radius: 12px; box-shadow: 0 0 24px rgba(255, 42, 133, 0.4);" />
</div>

---

## ✨ Features

- **Parametric Curve Morphing:** 45 evenly spaced butterflies per ring smoothly morphing between a classic cardioid heart curve and an organic butterfly silhouette as rings expand outward.
- **Dynamic Flapping Kinematics:** Individual flapping phases and speeds for every butterfly using sinusoidal horizontal wing scaling.
- **Atmospheric Stardust:** Drifting ambient particle field with glowing luminance oscillation.
- **Multi-Platform:**
  - **Desktop Edition:** Standalone Python script running on Pygame with hardware double-buffering.
  - **Web Edition:** Pure HTML5 Canvas 60 FPS implementation with responsive mobile touch support and zero external dependencies.

---

## 📐 Mathematical Formulation

### 1. Heart Curve
$$x(t) = 16 \sin^3(t)$$
$$y(t) = -(13 \cos(t) - 5 \cos(2t) - 2 \cos(3t) - \cos(4t))$$
$$\text{for } t \in [0, 2\pi)$$

### 2. Butterfly Radial Contour
$$r(t) = 15.0 + \cos(t) - 1.8 \cos(2t) - 4.6 \cos(4t)$$
$$x_b(t) = 1.12 \cdot r(t) \sin(t)$$
$$y_b(t) = -0.96 \cdot r(t) \cos(t)$$

### 3. Morph & Wing Flap
$$\text{morph}(s) = \text{smoothstep}(7.0, 22.0, s)$$
$$P(s, t) = P_{\text{heart}}(t) + \text{morph}(s) \cdot (P_{\text{butterfly}}(t) - P_{\text{heart}}(t))$$
$$\text{wingWidth}(t, i) = \text{baseWidth} \cdot (0.10 + 0.90 \cdot |\cos(\text{time} \cdot \text{speed}_i + \text{phase}_i)|)$$

---

## 🗂️ Repository Structure

```text
butterfly/
├── butterfly_tunnel.py      # Standalone Python Pygame desktop edition
├── requirements.txt         # Python dependencies (pygame)
├── index.html               # Pure single-file HTML5 Canvas Web edition (60 FPS)
├── python/
│   └── butterfly_tunnel.py  # Secondary module path
├── .gitignore               # Git ignore patterns
└── README.md                # Documentation & usage guide
```

---

## 🚀 Running the Project

### 1. Web Version
Simply open [`index.html`](index.html) in any modern web browser on desktop or mobile.
- **Move Mouse / Drag Touch:** Interactive perspective parallax tilt.
- **Tap Screen:** Accelerate tunnel rings.
- **`Space` key:** Pause / resume animation.
- **`R` key:** Replay build trace animation.

### 2. Python Pygame Version
```bash
git clone https://github.com/krrish-codes-it/butterfly.git
cd butterfly
pip install -r requirements.txt
python butterfly_tunnel.py
```

- **`R` key:** Rebuild rings.
- **`Esc` key:** Quit application.

---

<div align="center">
Coded with ❤️ by Krrish
</div>
