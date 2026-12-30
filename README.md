<div align="center">

# immersionpod

**Quick setup script that installs MPD, `ffmpeg`, and `impd` ready for Japanese audio immersion on Arch Linux.**

[![Quick Start](https://img.shields.io/badge/Quick_Start-Install-a6e3a1?style=for-the-badge&logo=archlinux&logoColor=1e1e2e)](#quick-start)
[![Report Issue](https://img.shields.io/badge/Support-Issues-f38ba8?style=for-the-badge&logo=github&logoColor=1e1e2e)](https://github.com/Praveensenpai/immersionpod/issues)

![Platform](https://img.shields.io/badge/Platform-Arch%20Linux-FCC624?style=flat-square&logo=archlinux&logoColor=black)
![License](https://img.shields.io/badge/License-MIT-89b4fa?style=flat-square)

</div>

---

## <img src="https://api.iconify.design/lucide/sparkles.svg?color=%23cba6f7" width="18" height="18" align="absmiddle" /> Features

| | Feature | What it does |
| :---: | :--- | :--- |
| <img src="https://api.iconify.design/lucide/package.svg?color=%2389b4fa" width="16" height="16" /> | **Installs Essentials** | Sets up `mpd`, `mpc`, and `ffmpeg` automatically via `pacman`. |
| <img src="https://api.iconify.design/lucide/download.svg?color=%23a6e3a1" width="16" height="16" /> | **Adds `impd`** | Installs the official `impd` audio-condensing command. |
| <img src="https://api.iconify.design/lucide/sliders.svg?color=%23cba6f7" width="16" height="16" /> | **Ready-to-Use Config** | Creates a PipeWire-friendly MPD config pointing to `~/Videos/Anime`. |

---

## <img src="https://api.iconify.design/lucide/download.svg?color=%2389b4fa" width="18" height="18" align="absmiddle" /> Quick Start

```bash
curl -fsSL https://raw.githubusercontent.com/Praveensenpai/immersionpod/main/install.sh | bash
```

Then run:

```bash
impd-setup
```

---

## License

MIT License · [Praveensenpai](https://github.com/Praveensenpai)
