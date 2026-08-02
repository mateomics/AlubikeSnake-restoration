# Alubike Snake Restoration

![Python](https://img.shields.io/badge/python-3.12-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![Status](https://img.shields.io/badge/status-in%20development-orange)

A fully reproducible restoration toolkit for recreating the original decals of a vintage Alubike Snake bicycle.

This repository generates high-quality SVG and PDF decals entirely from Python code. Instead of manually tracing graphics in a vector editor, every decal is described parametrically and exported programmatically.

The project aims to preserve the original aesthetics of the bicycle while providing editable, version-controlled artwork suitable for professional printing.

---

## Features

- Pure Python workflow
- Parametric vector graphics
- SVG generation
- PDF export
- Original dimensions preserved
- Editable color palette
- Automatic build system
- Version-controlled artwork

---

## Current Decals

- [ ] ALUBIKE
- [ ] SNAKE
- [ ] ATS
- [ ] ALLOY 6061
- [ ] USA Tubing
- [ ] Head Badge
- [ ] Rodrigo Jiménez Uribe
- [ ] RJU

---

## Repository Structure

```
AlubikeSnake-restoration/

assets/
palette/
decals/
output/

build.py
README.md
environment.yml
```

---

## Installation

```bash
git clone https://github.com/<username>/AlubikeSnake-restoration.git

cd AlubikeSnake-restoration

conda env create -f environment.yml

conda activate alubike
```

---

## Build

Generate every decal with

```bash
python build.py
```

Generated files are written to

```
output/
```

---

## Color Palette

Primary Red

```
#B22222
```

Gradient

```
#B22222 → #FF2400
```

White

```
#FFFFFF
```

Frame Color

```
#0F1138
```

---

## Motivation

This project began as the restoration of a family bicycle owned by Rodrigo Jiménez Uribe.

Rather than simply recreating stickers, the objective is to preserve the original visual identity of the frame while documenting the process as reproducible software.

Every graphic in this repository is generated from code.

---

## License

MIT
