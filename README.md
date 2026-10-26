## Warning please use it as your own risk as it's the first version soo you gotta pay attention it works on my sam a21s but still its my job to tell you...
# SamFlash

Not gonna yaap but this is a lightweight Qt6 GUI tool to flash Samsung Devices .. i know some people dont have acess to the windows Odin on linux, and even if odin is available on linux its CLI, and i know not much people are comfortable using it. This lightweight tool bridges the gap between the CLI heimdall (recovery), Odin and you as a GUI wrapper to make your life easier to flash your samsung devices...

---

## Features

- **Odin Mode (Odin4)**:
  - Supports all standard firmware partition slots: `BL`, `AP`, `CP`, `CSC`, and `UMS` and lists it as of exactly in windows odin.
  - Automatic handling for `.tar.md5` archives without lengthy file copying.
  - Toggles for Auto Reboot, Erase NAND, and Re-download.
- **Recovery Mode (Heimdall)**:
  - Flash custom recoveries (e.g., TWRP, OrangeFox) and `vbmeta` images with one click.
  - Option to prevent automatic reboot after flashing (experimental bc sometimes it works and sometimes dumb the reboot on me..💀️) .

---

## Dependencies

### Runtime Dependencies
- **Qt6** (`qt6-base`)
- **odin4** (for Odin mode)
- **heimdall** (for Recovery mode)

### Build Dependencies
- **CMake** (>= 3.16 whatever idk)
- **C++17** compatible compiler (`g++` or `clang++`)

---

## Building and Installing

### Arch Linux (PKGBUILD)

A `PKGBUILD` is included for Arch Linux and derived distributions:

```bash
makepkg -si
```

### Manual Build with CMake

```bash
# Clone the repository
git clone https://github.com/Anand-Rift/samflash.git
cd samflash

# Configure and compile
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build

# Run directly
./build/samflash

# (Optional) Install system-wide
sudo cmake --install build
```

---

## Usage

1. **Put your Samsung device into Download Mode**:
   - Power off the device.
   - Hold `Volume Down` + `Volume Up` and connect the USB cable to your PC .
   - Press `Volume Up` to confirm entry into Download Mode.
2. Launch `samflash` from terminal or application launcher.
3. Choose **Odin mode** or **Recovery mode**:
   - For stock ROM: Select your `BL`, `AP`, `CP`, and `CSC` tar archives.
   - For custom recovery: Select your recovery `.img` and optional `vbmeta.img`.
4. Click **Start** to begin flashing!!!!..

---
5.Subscribe to Anand-Rift on youtube (pls bro i need this)
## License

This project is licensed under the terms of the [GNU General Public License v3.0](LICENSE). you can use it and edit it as you like. this license is for professional looking.. 
