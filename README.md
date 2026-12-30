# fastfetch Pre-Compiled Builds

Pre-compiled [fastfetch](https://github.com/fastfetch-cli/fastfetch) binaries for weird Linux devices — TVs, routers, and anything else with a shell.

---

## Available Builds

| File | Target | Notes |
| --- | --- | --- |
| `fastfetchARM32` | ARM 32-bit (with NEON) | most ARM devices: routers, TVs, set-top boxes |
| `fastfetchnoneon` | ARM 32-bit (no NEON) | older ARM CPUs without NEON — check with `cat /proc/cpuinfo` |
| `fastfetch32or64` | x86 / x86_64 | 32-bit binary, runs on both 32 and 64-bit x86 Linux |
| `fastfetchRISCV32` | RISC-V 32-bit (rv32, double-float) | static musl build, tested in [LinuxPDF](https://github.com/ading2210/linuxpdf) (kernel 4.15) |

> **Note:** Kernel 4.x+ recommended. Older kernels may cause a Segmentation fault.

> Note: there is no arm64 build method  or run method (just change name shits and giggles)  because it is not worth it , however I had an ARM64 on the build folder.  Arm64 build is only for niche stuffs like Linux on a PNG images WASM ...
---

## Quick Install (on the device)

### Easy way — if package manager works

```bash
sudo apt update && sudo apt install fastfetch && fastfetch
```

> Swap `apt` for your distro's package manager if needed. Use `neofetch` as a fallback if fastfetch won't install.

### Using curl

```bash
curl -Lo fastfetch https://raw.githubusercontent.com/wikiepeidia/fastfetch-precomplied-builds/main/builds/fastfetchARM32 && chmod +x fastfetch && ./fastfetch
```

```bash
curl -Lo fastfetch https://raw.githubusercontent.com/wikiepeidia/fastfetch-precomplied-builds/main/builds/fastfetchnoneon && chmod +x fastfetch && ./fastfetch
```

```bash
curl -Lo fastfetch https://raw.githubusercontent.com/wikiepeidia/fastfetch-precomplied-builds/main/builds/fastfetch32or64 && chmod +x fastfetch && ./fastfetch
```

```bash
curl -Lo fastfetch https://raw.githubusercontent.com/wikiepeidia/fastfetch-precomplied-builds/main/builds/fastfetchRISCV32 && chmod +x fastfetch && ./fastfetch
```

### Using wget

```bash
wget -O fastfetch https://raw.githubusercontent.com/wikiepeidia/fastfetch-precomplied-builds/main/builds/fastfetchARM32 && chmod +x fastfetch && ./fastfetch
```

```bash
wget -O fastfetch https://raw.githubusercontent.com/wikiepeidia/fastfetch-precomplied-builds/main/builds/fastfetchnoneon && chmod +x fastfetch && ./fastfetch
```

```bash
wget -O fastfetch https://raw.githubusercontent.com/wikiepeidia/fastfetch-precomplied-builds/main/builds/fastfetch32or64 && chmod +x fastfetch && ./fastfetch
```

```bash
wget -O fastfetch https://raw.githubusercontent.com/wikiepeidia/fastfetch-precomplied-builds/main/builds/fastfetchRISCV32 && chmod +x fastfetch && ./fastfetch
```

### Copy from your machine via SCP

```bash
scp builds/fastfetchARM32 user@device-ip:/path/to/destination/
```

---

## Running the Binary

```bash
chmod +x fastfetchARM32 && ./fastfetchARM32
```

```bash
chmod +x fastfetchnoneon && ./fastfetchnoneon
```

```bash
chmod +x fastfetch32or64 && ./fastfetch32or64
```

```bash
chmod +x fastfetchRISCV32 && ./fastfetchRISCV32
```

---

## Screenshots

### WebOS (LG TV)

![WebOS Screenshot](images/webos.png)

[![Watch fastfetch on WebOS](https://img.youtube.com/vi/gYgz3eJipiM/hqdefault.jpg)](https://www.youtube.com/shorts/gYgz3eJipiM)

▶ [Watch on YouTube Shorts](https://www.youtube.com/shorts/gYgz3eJipiM)

### FPT Router

[![FPT Router Screenshot](images/fptrouter.png)](https://www.tiktok.com/@minhbelum/video/7628113351129795860)

▶ [Watch on TikTok](https://www.tiktok.com/@minhbelum/video/7628113351129795860)

### x86 GDB Linux

![GDB Screenshot](images/gdb.png)

### google collab

![Google Colab Screenshot](images/COLAB.png)

### alpine linux

#### Alpine linux on browser

![JS Linux Screenshot](images/jslinux.png)

#### Alpine linux on docker on Ubuntu server on vmware

![Alpine Linux Screenshot](images/alpine-docker-multi.jpg)

### tinycore linux on limbopc android

![TinyCore Linux Screenshot](images/2025-10-26-181536918.jpg)

[![Watch fastfetch on TinyCore Linux](https://img.youtube.com/vi/VpGlbQwPXLo/hqdefault.jpg)](https://www.youtube.com/shorts/VpGlbQwPXLo)

▶ [Watch on YouTube Shorts](https://www.youtube.com/shorts/VpGlbQwPXLo)

### linux pdf

![1796740217358](images/download.png)
---

### PNG image

> DopeOS was distributed on PNG and renaming to HTML would boot linux so technically is a PNG

![1798474227333](images/1798474227333.png)

### [WSM (Windows Subsystem for macOS)](https://github.com/mxhm11cr/WSM)

![WSM Screenshot](images/image.png)
> Notice: My own build doesn't work here yet and needs a rebuild (the screenshot above uses the official pre-built `fastfetch-macos-universal` binary). That said, for Apple devices you can just use Homebrew or any of the trillions of pre-built binaries out there — [Action Retro](https://www.youtube.com/@ActionRetro) on YouTube even ran builds on vintage PowerPC/68k Macs like a Mac Plus, so for Apple it's not really an issue TBH!

### Redmi A1 (ADB)

![Redmi A1 Screenshot](images/2026-12-10%20%285%29.png)
> Running `fastfetchARM32` via ADB on a Redmi A1 (`MT6761V/WBB`). Check out [XIAMOAI-220733SG-DESTRUCTION](https://github.com/wikiepeidia/XIAMOAI-220733SG-DESTRUCTION) for more experiments and "experience" things!


#### WASM android 

![iwisiatmp_5c5ffed7-bc50-4733-a55c-172689afb711.jpeg](images/tmp_5c5ffed7-bc50-4733-a55c-172689afb711.jpeg)

## Building From Source

Only needed if the pre-built binaries don't work for your device.

### Requirements

- Linux machine (VM, WSL, or bare metal)
- Internet access
- Terminal

### Step 1 — Install build tools

```bash
sudo apt install build-essential clang make git && sudo add-apt-repository universe && sudo apt update && sudo apt install gcc-arm-linux-gnueabihf g++-arm-linux-gnueabihf gcc-multilib g++-multilib
```

> Optional: install `apt-fast` to speed up downloads ~8x:
>
> ```bash
> sudo apt install aria2 && sudo add-apt-repository ppa:apt-fast/stable && sudo apt update && sudo apt install apt-fast
> ```
>
> Then replace `apt` with `apt-fast` in the command above.

### Step 2 — Clone fastfetch

```bash
git clone https://github.com/fastfetch-cli/fastfetch && cd fastfetch && mkdir -p build && cd build
```

### Step 3 — Build

#### ARM32 with NEON (most ARM devices)

```bash
cmake .. -DCMAKE_SYSTEM_NAME=Linux -DCMAKE_SYSTEM_PROCESSOR=arm -DCMAKE_C_COMPILER=arm-linux-gnueabihf-gcc -DCMAKE_CXX_COMPILER=arm-linux-gnueabihf-g++ -DCMAKE_C_FLAGS="-march=armv7-a -marm -mfpu=neon -mfloat-abi=hard" -DCMAKE_CXX_FLAGS="-march=armv7-a -marm -mfpu=neon -mfloat-abi=hard" -DCMAKE_EXE_LINKER_FLAGS="-static" -DENABLE_IMAGEMAGICK=OFF -DENABLE_RPM=OFF -DENABLE_SQLITE3=OFF -DENABLE_DBUS=OFF -DENABLE_DCONF=OFF -DENABLE_VULKAN=OFF -DENABLE_X11=OFF -DENABLE_WAYLAND=OFF -DENABLE_OPENCL=OFF -DENABLE_GLX=OFF -DENABLE_EGL=OFF -DENABLE_PULSE=OFF -DENABLE_DDCUTIL=OFF -DENABLE_DIRECTX_HEADERS=OFF -DENABLE_ELF=OFF -DENABLE_CHAFA=OFF && make -j$(nproc)
```

#### ARM32 without NEON (older/stripped ARM CPUs)

```bash
cd ~/somewhere/fastfetch && rm -rf CMakeFiles CMakeCache.txt && cmake . -DCMAKE_SYSTEM_NAME=Linux -DCMAKE_SYSTEM_PROCESSOR=arm -DCMAKE_C_COMPILER=/usr/bin/arm-linux-gnueabi-gcc -DCMAKE_CXX_COMPILER=/usr/bin/arm-linux-gnueabi-g++ -DCMAKE_C_FLAGS="-march=armv7-a -marm -mfpu=vfpv3-d16 -mfloat-abi=soft" -DCMAKE_CXX_FLAGS="-march=armv7-a -marm -mfpu=vfpv3-d16 -mfloat-abi=soft" -DCMAKE_EXE_LINKER_FLAGS="-static" -DENABLE_IMAGEMAGICK=OFF -DENABLE_RPM=OFF -DENABLE_SQLITE3=OFF -DENABLE_DBUS=OFF -DENABLE_DCONF=OFF -DENABLE_VULKAN=OFF -DENABLE_X11=OFF -DENABLE_WAYLAND=OFF -DENABLE_OPENCL=OFF -DENABLE_GLX=OFF -DENABLE_EGL=OFF -DENABLE_PULSE=OFF -DENABLE_DDCUTIL=OFF -DENABLE_DIRECTX_HEADERS=OFF -DENABLE_ELF=OFF -DENABLE_CHAFA=OFF && make -j$(nproc)
```

#### x86 / x86_64 (32-bit binary)

```bash
cmake .. -DCMAKE_SYSTEM_NAME=Linux -DCMAKE_SYSTEM_PROCESSOR=x86 -DCMAKE_C_COMPILER=gcc -DCMAKE_C_FLAGS="-m32" -DCMAKE_EXE_LINKER_FLAGS="-static" -DENABLE_IMAGEMAGICK=OFF -DENABLE_RPM=OFF -DENABLE_SQLITE3=OFF -DENABLE_DBUS=OFF -DENABLE_DCONF=OFF -DENABLE_VULKAN=OFF -DENABLE_X11=OFF -DENABLE_WAYLAND=OFF -DENABLE_OPENCL=OFF -DENABLE_GLX=OFF -DENABLE_EGL=OFF -DENABLE_PULSE=OFF -DENABLE_DDCUTIL=OFF -DENABLE_DIRECTX_HEADERS=OFF -DENABLE_ELF=OFF -DENABLE_CHAFA=OFF && make -j$(nproc)
```

#### RISC-V 32-bit

Uses [Zig](https://ziglang.org/) as the cross compiler (no `sudo` needed). Run from the `fastfetch` folder:

```bash
python3 -m venv ~/zig && ~/zig/bin/pip install ziglang cmake ninja
printf '#!/bin/sh\nexec ~/zig/bin/python -m ziglang cc -target riscv32-linux-musl -static "$@"\n' > ~/zig/cc
printf '#!/bin/sh\nexec ~/zig/bin/python -m ziglang ar "$@"\n' > ~/zig/ar
printf '#!/bin/sh\nexec ~/zig/bin/python -m ziglang ranlib "$@"\n' > ~/zig/ranlib
chmod +x ~/zig/cc ~/zig/ar ~/zig/ranlib
PATH=~/zig/bin:$PATH cmake -S . -B build-rv32 -G Ninja -DCMAKE_SYSTEM_NAME=Linux -DCMAKE_SYSTEM_PROCESSOR=riscv32 -DCMAKE_C_COMPILER=$HOME/zig/cc -DCMAKE_AR=$HOME/zig/ar -DCMAKE_RANLIB=$HOME/zig/ranlib -DCMAKE_C_FLAGS=-Wno-date-time -DCMAKE_BUILD_TYPE=Release -DBUILD_FLASHFETCH=OFF -DENABLE_IMAGE_LOGO=OFF -DENABLE_ZLIB=OFF -DENABLE_THREADS=OFF -DENABLE_LUA=OFF -DENABLE_WORDEXP=OFF -DENABLE_LTO=OFF -DENABLE_WCWIDTH=OFF -DENABLE_VULKAN=OFF -DENABLE_WAYLAND=OFF -DENABLE_XCB_RANDR=OFF -DENABLE_XRANDR=OFF -DENABLE_DRM=OFF -DENABLE_VADRM=OFF -DENABLE_VAX11=OFF -DENABLE_VDPAU=OFF -DENABLE_GIO=OFF -DENABLE_DCONF=OFF -DENABLE_EET=OFF -DENABLE_DBUS=OFF -DENABLE_SQLITE3=OFF -DENABLE_RPM=OFF -DENABLE_EGL=OFF -DENABLE_GLX=OFF -DENABLE_OPENCL=OFF -DENABLE_ELF=OFF -DENABLE_LIBZFS=OFF
PATH=~/zig/bin:$PATH cmake --build build-rv32
```

---

## License

fastfetch is MIT licensed: <https://github.com/fastfetch-cli/fastfetch/blob/dev/LICENSE>
