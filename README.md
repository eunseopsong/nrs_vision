# 🦾 nrs_vision — UR10e Hand-Following Polishing System (2026-1 URP)

This repository is a ROS 2-based research project that combines **Intel RealSense**, **MediaPipe**, and **MuJoCo** to track a user’s hand in real time and control a **UR10e polishing system**.

> ⚠️ **Important**
> - Large model files and datasets are intentionally excluded from this repository.
> - Before running this project on a new machine, also check `SETUP_EXTERNAL_ASSETS.md` if your local setup depends on external assets.

---

## Overview

This project provides:

- **Vision**: MediaPipe-based 3D index-tip tracking using RealSense depth.
- **Control**: A central FSM-based controller (`STANDBY`, `FOLLOWING`, `TEACHING`, `PLAYBACK`).
- **Simulation**: MuJoCo-based UR10e simulation and ROS 2 bridge.
- **Hardware**: UR10e + Intel RealSense camera.

---

## Recommended Platform

- **OS**: Ubuntu 22.04 LTS
- **ROS**: ROS 2 Humble
- **Python**: 3.10
- **Conda environment name**: `env_hand`
- **MuJoCo**: 3.1.x or newer

> This README focuses on the **Python/Conda environment setup** required to run this repository. ROS 2 Humble should already be installed system-wide on Ubuntu 22.04.

---

## Repository Structure

```text
.
├── central/                          # Central FSM controller
│   └── nrs_central_controller_v17.py
├── mp_hand_tracking/                 # Vision node (MediaPipe + RealSense)
│   └── realsense_mediapipe_v7.py
├── simulation_mujoco/                # MuJoCo simulation and ROS 2 bridge
│   ├── ros2_mujoco_pure_v5.py
│   └── ur10e_update.xml
├── references/                       # Optional reference material / old data
└── docs/                             # Handover docs, PDFs, notes
```

---

## 1. Create the Conda Environment

```bash
conda create -n env_hand python=3.10 pip -y
conda activate env_hand
```

Upgrade the basic packaging tools first:

```bash
python -m pip install --upgrade pip setuptools wheel
```

---

## 2. Install the Core Python Dependencies

This repository previously hit multiple import issues around `mediapipe`, `matplotlib`, and missing secondary dependencies. Install everything below **together** from the beginning.

```bash
python -m pip install \
  "numpy<2" \
  "matplotlib<3.9" \
  Pillow \
  python-dateutil \
  attrs \
  "mediapipe==0.10.13" \
  "mujoco>=3.1,<4" \
  open3d \
  opencv-python
```

### Why these pins?

- `numpy<2`: avoids ABI/import crashes with packages compiled against NumPy 1.x.
- `mediapipe==0.10.13`: known-good version used in this project setup.
- `Pillow`, `python-dateutil`, `attrs`: explicitly installed because they caused missing-module errors during setup.

---

## 3. Install `pyrealsense2`

Choose **one** of the following depending on the camera you use.

### Option A — L515 (recommended for this repository)

The L515 is known to be sensitive to SDK versioning. For this repository, use the pinned version below:

```bash
python -m pip install pyrealsense2==2.53.1.4623
```

### Option B — D435 / D435i

If you are using a D435/D435i instead of L515, you can use a newer `pyrealsense2` build:

```bash
python -m pip install pyrealsense2==2.57.7.10387
```

> Do **not** install both versions in the same environment.
> If you want to switch cameras later, reinstall `pyrealsense2` after uninstalling the previous one.

Example switch:

```bash
python -m pip uninstall -y pyrealsense2
python -m pip install pyrealsense2==2.53.1.4623
```

---

## 4. Recommended Shell Initialization Before Running

Every new terminal:

```bash
cd ~/nrs_vision
conda activate env_hand
source /opt/ros/humble/setup.bash
export PYTHONNOUSERSITE=1
```

### Why `PYTHONNOUSERSITE=1`?

This prevents Python from accidentally importing old packages from `~/.local/lib/python3.10/site-packages`, which can otherwise conflict with the packages inside your conda environment.

---

## 5. Verify the Environment

Run this before launching the project:

```bash
python - <<'PY'
import sys
import numpy
import mediapipe
import pyrealsense2
import mujoco
import open3d
import cv2
import PIL
import dateutil
import attr

print("python       :", sys.version)
print("numpy        :", numpy.__version__)
print("mediapipe    :", mediapipe.__version__)
print("pyrealsense2 :", pyrealsense2.__version__)
print("mujoco       :", mujoco.__version__)
print("open3d       :", open3d.__version__)
print("opencv       :", cv2.__version__)
print("Pillow       :", PIL.__version__)
print("dateutil     :", dateutil.__version__)
print("attr import  : OK")
PY
```

Also verify that your terminal is using the expected interpreter and `pip`:

```bash
which python
python -m pip --version
```

Both should point to the `env_hand` conda environment.

---

## 6. RealSense Notes

### For L515 users

- Keep the camera on **USB 3.0**.
- If camera enumeration fails, first check the camera in:

```bash
realsense-viewer
```

- If L515 behaves inconsistently with newer SDK stacks on your machine, keep using the pinned `pyrealsense2==2.53.1.4623` environment.

### For D435 / D435i users

- The D435 line is generally less sensitive than L515 in this repository.
- If your code is written specifically around the L515 pipeline, verify the stream configuration and depth settings before switching cameras.

---

## 7. Run the Project

All modules operate as independent ROS 2 nodes.

### 7.1 MuJoCo bridge

Use the actual file present in your repository.

```bash
python3 simulation_mujoco/ros2_mujoco_pure_v5.py
```

### 7.2 Vision node (RealSense + MediaPipe)

```bash
python3 mp_hand_tracking/realsense_mediapipe_v7.py
```

### 7.3 Central controller

```bash
python3 central/nrs_central_controller_v17.py
```

---

## 8. Operating Modes / Gestures

- **IDLE**: Robot standby state.
- **FOLLOWING**: The robot follows the user’s index fingertip in real time.
- **ESTOP**: Emergency stop.
- **DEBUG / PLAYBACK**: Replay a recorded polishing trajectory.

> The exact gesture mapping may depend on the current controller implementation in `central/`.

---

## 9. Troubleshooting

### 9.1 NumPy ABI crash

If you see an error like:

```text
A module that was compiled using NumPy 1.x cannot be run in NumPy 2.x
AttributeError: _ARRAY_API not found
```

fix it with:

```bash
python -m pip install "numpy<2"
```

---

### 9.2 `No module named 'PIL'`

```bash
python -m pip install Pillow
```

---

### 9.3 `No module named 'dateutil'`

```bash
python -m pip install python-dateutil
```

---

### 9.4 `No module named 'attr'`

```bash
python -m pip install attrs
```

---

### 9.5 `No module named 'pyrealsense2'`

Install the correct RealSense package version for your camera:

```bash
# L515
python -m pip install pyrealsense2==2.53.1.4623

# D435 / D435i
python -m pip install pyrealsense2==2.57.7.10387
```

---

### 9.6 Conda environment is active, but Python still imports the wrong packages

Run:

```bash
which python
python -m pip --version
export PYTHONNOUSERSITE=1
```

If needed, reinstall the environment cleanly.

---

## 10. Quick Setup Summary

If you want the shortest reproducible setup flow for **L515**, use this:

```bash
conda create -n env_hand python=3.10 pip -y
conda activate env_hand
python -m pip install --upgrade pip setuptools wheel
python -m pip install \
  "numpy<2" \
  "matplotlib<3.9" \
  Pillow \
  python-dateutil \
  attrs \
  "mediapipe==0.10.13" \
  "mujoco>=3.1,<4" \
  open3d \
  opencv-python \
  pyrealsense2==2.53.1.4623
cd ~/nrs_vision
source /opt/ros/humble/setup.bash
export PYTHONNOUSERSITE=1
python3 mp_hand_tracking/realsense_mediapipe_v7.py
```

For **D435 / D435i**, replace the last package with:

```bash
pyrealsense2==2.57.7.10387
```

---

## 11. Notes

- This repository was previously named differently; this README assumes the current repository name is **`nrs_vision`**.
- If local filenames differ from the examples above, use the filenames that actually exist in your repository.
- External assets, large datasets, and checkpoint files are not included in this repository.

