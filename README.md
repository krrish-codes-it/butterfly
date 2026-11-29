# Neon Purple Lily Animation 🌸

A Python-generated 3D-style animated Oriental lily bouquet, recolored in Errorythm's neon-purple visual theme with an interactive 60 FPS WebGL live edition and auto-playing background music.

[![Live on Vercel](https://img.shields.io/badge/Live%20Website-Vercel-ff0065?style=for-the-badge&logo=vercel&logoColor=white)](https://butterfly-krrish21.vercel.app)
[![GitHub Repo](https://img.shields.io/badge/GitHub-butterfly-181717?style=for-the-badge&logo=github)](https://github.com/krrish-codes-it/butterfly)
[![Python Script](https://img.shields.io/badge/Python-OpenCV%20%2B%20NumPy-6ee787?style=for-the-badge&logo=python&logoColor=white)](errorythm_lily_neon_purple.py)

---

### 🔗 Live Deployment Link
👉 **Live Interactive Website:** [https://butterfly-krrish21.vercel.app](https://butterfly-krrish21.vercel.app)

---

<p align="center">
  <img src="preview.png" alt="Neon purple lily bouquet preview" width="320" style="border-radius: 12px; box-shadow: 0 0 24px rgba(255, 0, 101, 0.4);" />
</p>

## Features

- Three animated Oriental lilies with buds, stems, leaves, petals, and stamens
- Midnight-purple background with electric-violet and lavender highlights
- Floating particles and botanical-style HUD details
- Vertical output: **1080 × 1920**
- Frame rate: **30 FPS**
- Duration: **13 seconds**
- MP4 encoding with H.264 through FFmpeg

## Requirements

- Python 3.10 or newer
- NumPy
- OpenCV for Python
- FFmpeg installed and available on your system `PATH`

## Installation

Clone the repository and open its folder:

```bash
git clone https://github.com/YOUR-USERNAME/errorythm-neon-purple-lily.git
cd errorythm-neon-purple-lily
```

Install the Python packages:

```bash
py -m pip install -r requirements.txt
```

Check that FFmpeg is available:

```bash
ffmpeg -version
```

## Run the animation

Render the complete MP4:

```bash
py errorythm_lily_neon_purple.py
```

The video is saved in the project folder as `lily_3d_botanical_animation.mp4`.

Render preview keyframes instead:

```bash
py errorythm_lily_neon_purple.py --preview
```

Preview frames are saved in a `lily_preview/` folder.

## Project structure

```text
errorythm-neon-purple-lily/
├── errorythm_lily_neon_purple.py
├── preview.png
├── requirements.txt
├── .gitignore
└── README.md
```

## Troubleshooting

- **`ffmpeg` is not recognized:** install FFmpeg and add its `bin` directory to the Windows `PATH`, then reopen the terminal.
- **Missing Python packages:** run `py -m pip install -r requirements.txt`.
- **Use the Python launcher on Windows:** `py` is used in the commands above. On other systems, replace it with `python3` if needed.

## Creator

Made for **Errorythm** — Build. Break. Rebuild.

Instagram: [@errorythm_](https://www.instagram.com/errorythm_/)
