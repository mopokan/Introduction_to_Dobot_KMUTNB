# Introduction to Dobot — KMUTNB

Lab material for controlling a **Dobot Magician** arm from Python, including a
colour-based pick-and-place demo driven by a USB camera.

The `pydobot` library in this repository is a **modified copy** of the upstream
project. It is vendored here on purpose: the lab scripts depend on changes that
the released version does not have. Do **not** `pip install pydobot` — see
[pydobot/NOTICE.md](pydobot/NOTICE.md) for the full list of changes and the
reason the stock library breaks.

## Requirements

- [Miniconda or Anaconda](https://docs.conda.io/projects/miniconda/en/latest/)
- A Dobot Magician connected over USB
- A USB camera, for the camera lab only
- Windows users: the CP210x USB-to-UART driver from
  https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers

## Setup

Clone the repository and create the conda environment. The library itself needs
no installation — it is already in the `pydobot/` folder.

```bash
git clone https://github.com/mopokan/Introduction_to_Dobot_KMUTNB.git
cd Introduction_to_Dobot_KMUTNB
conda env create -f environment.yml
conda activate dobot-kmutnb
```

That reads [environment.yml](environment.yml) and builds an environment named
`dobot-kmutnb` with Python 3.12 and the three libraries at the versions the lab
machine runs.

Activate the environment again in every new terminal before running a script:

```bash
conda activate dobot-kmutnb
```

To check the environment is healthy:

```bash
python -c "import cv2, serial, numpy, pydobot; print('ok')"
```

Run that from inside the repository folder — `pydobot` is only importable from
there. If it prints `ok`, you are ready.

### Updating the environment later

If `environment.yml` changes, update in place rather than recreating:

```bash
conda env update -f environment.yml --prune
```

`--prune` removes conda packages that are no longer listed, but it does not
remove pip-installed ones. If the pip versions change, recreate the environment
instead.

### Removing the environment

```bash
conda deactivate
conda env remove -n dobot-kmutnb
```

### Without conda

If you cannot use conda, a plain virtual environment works too —
[requirements.txt](requirements.txt) lists the same dependencies:

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

## How the vendored library is found

The scripts import the library with a plain `import pydobot`. Python puts the
**script's own directory** first on the import path, so a script in this folder
always loads the `pydobot/` copy next to it — even if you launch it by absolute
path from some other directory, and even if a different `pydobot` is installed
in the active environment. The vendored copy wins.

Two consequences worth knowing:

- Copying a lab script out of this folder breaks it. Keep the script and the
  `pydobot/` folder together.
- The health-check command above uses `python -c`, which does **not** get that
  directory. Run it from inside the repository folder, or it will either fail or
  import an unrelated `pydobot`.

You do not need to uninstall anything. If you would rather be certain the
environment holds no competing copy:

```bash
pip uninstall pydobot pydobot2
```

## Finding the serial port

Each script opens the arm with a hard-coded port near the top:

```python
device = pydobot.Dobot(port= "/dev/ttyUSB0")
```

Change that string to match your machine:

- **Linux**: `/dev/ttyUSB0` — confirm with `ls /dev/ttyUSB*`
- **macOS**: `/dev/tty.usbserial-XXXX` — confirm with `ls /dev/tty.*`
- **Windows**: `COM3`, `COM4`, … — check Device Manager under *Ports*

On Linux, `Permission denied` means your user is not in the `dialout` group:

```bash
sudo usermod -aG dialout $USER
```

Log out and back in for the change to take effect.

## Scripts

### `Dobot-control-lab.py`

Teach-and-replay pick-and-place. Two prompts, in order.

First prompt — `New set(-ns),Pre set(press any key and enter):`

- Type `-ns` to record a **new set**. The script captures the current pose as
  home, asks how many movements you want, then for each one you move the arm by
  hand to the target and type `y` to capture that pose. All poses are written to
  `DoBot_position_info`, overwriting whatever was there.
- Press Enter (or any other key) to skip recording and use the stored file.

Second prompt — `Are you ready?(y|n):`

- Type `y` to replay. Anything else prints `Error` and exits without moving.

The replay moves to the home pose, then walks the taught waypoints, alternating
the suction cup: odd-numbered waypoints pick up, even ones release. It ends back
at the home pose.

If the file holds an even number of entries the pick/release pairing cannot come
out even, so the script prints a warning, stops the alternating loop one
waypoint early, and moves to the final waypoint with a plain `move_to()`
instead. Recording an odd number of entries — that is, an even number of
movements — avoids this. The sample `DoBot_position_info` has seven entries and
takes the normal path.

```bash
python Dobot-control-lab.py
```

### `Dobot-control-with-camera-lab.py`

Camera-driven pick-and-place with colour sorting and stacking. It prompts for a
command:

| Command | Action |
|---|---|
| `-h` | Print the command list |
| `-np` | Record a **new profile** — 8 pick positions, then camera levelling |
| `y` | Run the sorting routine using the stored profile |
| `-hm` | Send the arm to its home position |

**`-np` (new profile).** Captures the current pose as home, then asks you eight
times to move the arm by hand to a pick position and type `y`. The nine poses
are written to `DoBot_position_info`. A levelling window then opens showing a
vertical guide line; align the camera to it and press `q` to finish.

**`y` (run).** Opens the camera for 250 frames and detects coloured objects,
splitting them by image position: objects left of x = 260 px are items to pick,
objects right of x = 260 px are the existing stacks. The stacking routine works
out where each item should go, then the arm visits the odd-numbered taught
positions to pick up and places each item on the computed stack position.

Three things to calibrate before running:

- **Colour ranges** — the `boundaries` list in `color_detection()`, four
  lower/upper HSV pairs for red, green, blue and yellow. Get the numbers from
  `Find_HSV.py`.
- **Pick height** — `z = -49` in the run branch, the height the suction cup
  descends to when picking.
- **Stacking heights** — `zo = -48` (table level) and `z = 28.862` (height of
  one object) in `stacking_system()`.

```bash
python Dobot-control-with-camera-lab.py
```

### `Find_HSV.py`

Trackbar tool for finding the HSV range of a colour. It opens one window
showing the camera feed, the mask and the masked result side by side, with six
sliders. Hold the object in front of the camera and drag the sliders until only
that object shows up white in the middle panel, then read the six slider values
and copy them into the `boundaries` list in the camera lab script. Press `q` to
quit.

```bash
python Find_HSV.py
```

## `DoBot_position_info`

A plain-text file holding one Python list of `[x, y, z]` coordinates in
millimetres. The first entry is the home pose the arm returns to; the rest are
the taught waypoints. It is overwritten every time you record a new set, so
copy it to another filename if you want to keep a trajectory. Point the
`filename` variable at that copy to replay it.

## Library API added by the modification

Beyond the upstream `move_to()` and `suck()`, the vendored library provides:

| Method | Behaviour |
|---|---|
| `pose()` | Returns `(x, y, z, r, j1, j2, j3, j4)` as a plain tuple |
| `move_to_J(x, y, z, r)` | Jump move — lifts, travels, lowers. Clears obstacles |
| `move_to_L(x, y, z, r=0.)` | Linear move — straight line through Cartesian space |

## Known issue

Both scripts read the home position out of `DoBot_position_info` like this:

```python
q = positionData[0][0]
w = positionData[0][1]
e = positionData[0][1]
```

The third line should be `positionData[0][2]`. As written, the home move is
given the y value as its z, so the arm returns to the wrong height — higher
than taught with the sample data, which is harmless, but it is not the pose you
recorded. Fix it by changing that line to `[0][2]` in both scripts.

## Safety

Keep the workspace clear and stay within reach of the power switch while the
arm is moving. A wrong coordinate can drive the arm into the table.

## Licensing

The lab scripts in the repository root are under the licence in
[LICENSE.txt](LICENSE.txt). The `pydobot/` directory is third-party MIT code
and carries its own [LICENSE.txt](pydobot/LICENSE.txt), which must stay with
those files in any copy or redistribution.
