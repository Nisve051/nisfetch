# NISFETCH

### Your system. Every detail. One command.

**NISFETCH** is a fast, lightweight, and highly customizable system information utility written in C.

It provides detailed information about your operating system, hardware, desktop environment, storage, memory, graphics devices, and virtualization environment — directly in your terminal.

I developed NISFETCH with a simple goal: **deliver extensive and accurate system information with minimal execution time and memory overhead.**

The project is open-source, distributed under the MIT License, and designed to work across different Linux environments, including desktop systems, headless servers, virtual machines, and Android through Termux.

**Current version:** `3.13.11 FINAL`  
**Language:** C11  
**License:** MIT  
**Developer:** Nisve  
**Repository:** https://github.com/Nisve051/nisvefetch

---

## 1. About the Project

NISFETCH is my independent implementation of a terminal-based system information utility.

The project was inspired by Fastfetch and other system information tools, but **NISFETCH is not a Fastfetch fork, modified release, or rebranded implementation**.

Its source code, detection mechanisms, configuration system, performance optimizations, and development process are independent.

My primary development priorities are:

- **Performance:** extremely low startup latency.
- **Accuracy:** real system information instead of fabricated measurements.
- **Efficiency:** minimal memory consumption and unnecessary system calls.
- **Compatibility:** support for different Linux distributions and execution environments.
- **Modularity:** configurable information modules and output presets.
- **Customization:** configurable layouts, colors, logos, and images.
- **Transparency:** publicly available source code and reproducible benchmark procedures.

NISFETCH is intended to be useful for ordinary Linux users, developers, hardware enthusiasts, and system administrators.

---

## 2. Features

NISFETCH provides an extensive collection of system detection capabilities.

### Operating System

- Distribution name and version.
- System architecture.
- Linux kernel version.
- Init system.
- System uptime.
- Boot information.
- Installed package counts.
- Locale and language settings.

### Processor

- CPU manufacturer and model.
- Logical processor count.
- CPU frequency.
- CPU temperature when available.
- Additional hardware information.

### Graphics

- GPU manufacturer and model.
- Active graphics driver.
- GPU temperature when accessible.
- Virtual graphics adapter detection.

### Memory

- Total system RAM.
- Used memory.
- Available memory.
- Memory utilization percentage.
- Memory type when detectable.
- Swap information.

### Storage

- Mounted filesystems.
- Total and used disk space.
- Available capacity.
- Filesystem type.
- Individual mount-point statistics.

### Desktop Environment

- Desktop environment.
- Window manager.
- Wayland or X11.
- Terminal emulator.
- Shell and shell version.
- Themes and icons.
- Fonts and cursor configuration when available.

### Displays

- Display resolution.
- Refresh rate.
- Connection identifier.
- Active DRM/KMS display information.
- Virtual display detection.

### Virtualization

- Hypervisor detection.
- KVM/QEMU identification.
- Virtual GPU information.
- Virtual display information.
- Adaptive operation in virtualized and headless environments.

### Additional Capabilities

- Configurable module selection.
- Named presets.
- JSON output.
- Custom ASCII logos.
- Custom image support.
- Detailed performance profiling.
- Adaptive detection across different environments.

Some values depend on operating system permissions, available hardware interfaces, and installed components.

NISFETCH does not guarantee that every measurement will be available on every device.

---

## 3. Supported Platforms

NISFETCH primarily targets Linux-based systems.

| Platform | Intended support |
|---|---|
| Arch Linux | Primary development platform |
| Debian | Tested desktop/server environments |
| Ubuntu | Linux compatibility target |
| Fedora | Linux compatibility target |
| Alpine Linux | Linux compatibility target |
| Android / Termux | Adaptive support |
| KVM / QEMU | Virtualization-aware detection |
| Headless Linux | Supported usage scenario |

Platform compatibility may vary depending on compiler availability, libraries, permissions, and system interfaces.

### Primary Development Environment

NISFETCH is developed and benchmarked primarily on the following system:

| Component | Specification |
|---|---|
| OS | Arch Linux x86_64 |
| CPU | AMD Ryzen 7 5700X |
| CPU configuration | 8 cores / 16 threads |
| GPU | AMD Radeon RX 6700 XT |
| RAM | 32 GiB DDR4 |
| Window manager | Hyprland |
| Display server | Wayland |
| Terminal emulator | Kitty |

Additional testing has been performed on Debian running inside KVM/QEMU with a single virtual CPU.

---

## 4. Installation

NISFETCH is distributed as open-source code.

**You do not need to download or extract a ZIP archive.**

Clone the repository, install the required dependencies, and run the included installer.

### 4.1. Arch Linux

Install the dependencies:

```bash
sudo pacman -S --needed \
  git \
  base-devel \
  libpng \
  giflib \
  zlib
```

Clone the project:

```bash
git clone https://github.com/Nisve051/nisvefetch.git
cd nisvefetch
```

Build and install:

```bash
sh install.sh
```

Verify the installation:

```bash
~/.local/bin/nisfetch --version
```

If `~/.local/bin` is already in your `PATH`, you can simply run:

```bash
nisfetch
```

Otherwise, add it:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

For permanent Bash configuration:

```bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
```

#### Build with CMake

Instead of `install.sh`, the project can be built directly with CMake (3.13 or newer):

```bash
cmake -S . -B build
cmake --build build
./build/nisfetch --version
```

The binary is produced at `build/nisfetch`. CMake only builds the program and does not install it. The build uses the same flags as the installer (`-std=c11 -O2 -Wall -Wextra`) and links against `libpng`, `giflib`, `zlib`, `libm` and `libdl`.

#### Build an Arch Linux package

The repository includes a `PKGBUILD` that builds the package with CMake from the local checkout, so nothing is cloned or downloaded:

```bash
makepkg -f      # build the package only
makepkg -si     # build and install it with pacman
```

To install an already built package:

```bash
sudo pacman -U nisfetch-*-x86_64.pkg.tar.zst
```

`makepkg` places `src/`, `pkg/` and the `*.pkg.tar.zst` files next to the `PKGBUILD`. The package installs the binary to `/usr/bin/nisfetch`, the license to `/usr/share/licenses/nisfetch/` and the example configuration to `/usr/share/doc/nisfetch/`.

Unlike `install.sh`, the package does not prepare the Pacman package index. It is created on the first run.

### 4.2. Debian / Ubuntu

Install build dependencies:

```bash
sudo apt update

sudo apt install -y \
  git \
  build-essential \
  libpng-dev \
  libgif-dev \
  zlib1g-dev
```

Clone and install:

```bash
git clone https://github.com/Nisve051/nisvefetch.git
cd nisvefetch
sh install.sh
```

Verify:

```bash
~/.local/bin/nisfetch --version
```

### 4.3. Fedora

```bash
sudo dnf install \
  git \
  gcc \
  make \
  libpng-devel \
  giflib-devel \
  zlib-devel
```

Then:

```bash
git clone https://github.com/Nisve051/nisvefetch.git
cd nisvefetch
sh install.sh
```

### 4.4. Alpine Linux

```bash
sudo apk add \
  git \
  build-base \
  libpng-dev \
  giflib-dev \
  zlib-dev
```

Then clone the repository and run `sh install.sh`.

### 4.5. Android / Termux

Install the necessary packages:

```bash
pkg update

pkg install \
  git \
  clang \
  libpng \
  giflib \
  zlib
```

Clone the repository:

```bash
git clone https://github.com/Nisve051/nisvefetch.git
cd nisvefetch
```

Install:

```bash
sh install.sh
```

The installer detects Termux and uses its executable installation directory.

Not all desktop and hardware modules are available on Android.

---

## 5. How the Installer Works

NISFETCH includes a portable shell installer named `install.sh`.

The installer:

1. Detects an available C compiler.
2. Selects an installation directory.
3. Creates a temporary build directory.
4. Compiles the NISFETCH source code.
5. Creates a backup of an existing destination binary when present.
6. Installs the new executable using a staged replacement.
7. Checks the installed program version.
8. Prepares a validated package index on supported Pacman systems.

The standard Linux installation destination is:

```text
~/.local/bin/nisfetch
```

NISFETCH is compiled using the C11 standard and optimized compilation settings.

The default compilation command uses options equivalent to:

```bash
cc -std=c11 -O2 -pipe -Wall -Wextra \
  src/nisfetch.c \
  -o nisfetch \
  -lm -lpng -lgif -lz -ldl
```

Actual compiler selection is handled by the installation script.

### Install Without Root Permissions

A regular installation is performed within the user's home directory.

Root access is not required for the NISFETCH installation itself, although installing system dependencies may require administrative privileges.

### Existing Installation Backups

If the target executable already exists, the installer creates a backup before replacing it.

This makes recovery easier if an update introduces unexpected behavior.

**Important:** installing from source replaces the NISFETCH binary at the selected destination. Users who maintain a custom build should preserve it or test updates in a separate environment first.

---

## 6. Usage

### Default Output

```bash
nisfetch
```

Displays the standard system information panel and original Tux artwork.

### Display Version

```bash
nisfetch --version
```

### Help

```bash
nisfetch --help
```

### Disable the Logo

```bash
nisfetch --no-logo
```

### Disable Colors

```bash
nisfetch --no-color
```

### Plain Text Output

```bash
nisfetch --no-logo --no-color
```

### List Available Modules

```bash
nisfetch --list-modules
```

### Select Specific Modules

```bash
nisfetch --modules cpu:gpu:memory:display
```

### List Presets

```bash
nisfetch --list-presets
```

### Full Information Preset

```bash
nisfetch --preset full
```

### JSON Output

```bash
nisfetch --format json
```

### Detailed Profiling

```bash
nisfetch --profile-deep
```

The installed build's `--help` output is the authoritative reference for available options.

---

## 7. Customization

NISFETCH includes configuration and presentation capabilities for users who want to customize its appearance and displayed information.

The repository provides:

```text
config.example.jsonc
```

This file contains an example configuration for the current version.

### Module Selection

You can select only the information you need:

```bash
nisfetch --modules cpu:gpu:memory
```

For display information:

```bash
nisfetch --modules display
```

For a fuller system overview:

```bash
nisfetch --preset full
```

### Logos

NISFETCH includes its original large Tux ASCII artwork.

The default logo is designed to work alongside the system information panel.

Custom images are optional and do not replace the default logo unless explicitly selected.

### Colors and Layouts

NISFETCH provides configurable display behavior, including color-related settings and module selection.

For exact configuration keys, refer to `config.example.jsonc` and the installed application's help output.

---

## 8. Custom Images

NISFETCH supports custom image input.

Example:

```bash
nisfetch --image "$HOME/Pictures/avatar.png"
```

Other file types may be used depending on available decoders.

### Native Formats

NISFETCH 3.13.11 includes native support for decoding:

- PNG
- GIF

### Additional Formats with ImageMagick

ImageMagick provides optional support for additional image formats.

Install on Arch Linux:

```bash
sudo pacman -S --needed imagemagick
```

Install on Debian/Ubuntu:

```bash
sudo apt install imagemagick
```

Depending on the local ImageMagick installation, additional supported formats may include:

- JPEG
- WebP
- BMP
- TIFF
- TGA
- PNM

Some formats require additional delegates, libraries, or compatible security policies.

Image decoding is also subject to resource and image dimension limits.

### Terminal Compatibility

Image decoding and image display are different operations.

Successful image decoding does not automatically guarantee that every terminal emulator supports the requested rendering method.

Regular text and ASCII output do not require graphics protocol support.

---

## 9. Virtualization and Headless Environments

NISFETCH is designed to operate on both physical systems and virtual machines.

I have specifically tested detection on KVM/QEMU environments.

Example virtualized system information:

```text
Hypervisor: KVM / QEMU
Virtual GPU: Cirrus Logic GD 5446
Virtual Display: VGA-1: 1024x768 @ 60 Hz
```

Virtualization detection can help identify guest hardware instead of incorrectly reporting the host machine's physical devices.

### Active Display Detection

One challenge in virtualized environments is determining the actual active display mode.

A display's supported modes do not necessarily represent its active resolution or refresh rate.

NISFETCH attempts to retrieve active display information through available DRM/KMS interfaces.

When the necessary information is inaccessible, the program avoids fabricating measurements.

### Headless Servers

On servers without a graphical session, desktop-specific information may be omitted.

Other modules, including operating system, processor, memory, package, and storage information, remain useful.

---

## 10. Performance and Benchmarks

Performance is a central part of NISFETCH development.

I regularly benchmark NISFETCH against Fastfetch to identify potential regressions and evaluate optimizations.

The following results were collected from real tests on my systems.

They are not theoretical estimates.

### 10.1. Main Benchmark — Warm System

**Environment:** Arch Linux, AMD Ryzen 7 5700X, 32 GiB RAM.

Benchmark command:

```bash
hyperfine --shell=none --warmup 20 --runs 200 \
  'nisfetch' \
  'fastfetch'
```

Test parameters:

- 20 warmup runs.
- 200 measured executions per command.
- No intermediate shell.
- Default application commands.

#### Results

| Metric | NISFETCH 3.13.11 | Fastfetch |
|---|---:|---:|
| Mean execution time | **2.0 ms** | 6.0 ms |
| Standard deviation | 0.2 ms | 0.2 ms |
| Minimum execution time | 1.7 ms | 5.5 ms |
| Maximum execution time | 2.7 ms | 6.9 ms |
| Average memory | **5.2 MiB** | 10.6 MiB |
| Minimum memory | 4.9 MiB | 10.2 MiB |
| Maximum memory | 5.4 MiB | 10.9 MiB |

**Observed performance:**

- NISFETCH completed approximately 3.0 times faster.
- NISFETCH used approximately 51% less memory.
- The average startup-time difference was approximately 4.0 milliseconds.

These numbers represent measured performance on the specified system.

### 10.2. Cold Filesystem Cache Benchmark

To measure performance after clearing reclaimable Linux filesystem caches, I used:

```bash
sudo -v

hyperfine --shell=none --runs 30 \
  --prepare 'sudo sh -c "sync; echo 3 > /proc/sys/vm/drop_caches"' \
  'nisfetch' \
  'fastfetch'
```

Before each measured execution, the preparation command invokes `sync` and requests that the Linux kernel drop reclaimable caches.

This includes page-cache and filesystem metadata caches.

**This is not equivalent to rebooting the operating system.** Persistent application-maintained caches may remain available.

#### Results

| Metric | NISFETCH 3.13.11 | Fastfetch |
|---|---:|---:|
| Mean execution time | **10.5 ms** | 37.1 ms |
| Standard deviation | 0.6 ms | 1.2 ms |
| Minimum execution time | 9.9 ms | 34.6 ms |
| Maximum execution time | 12.7 ms | 39.4 ms |
| Average memory | **5.1 MiB** | 10.6 MiB |
| Minimum memory | 4.9 MiB | 10.1 MiB |
| Maximum memory | 5.3 MiB | 10.8 MiB |

**Observed performance:**

- NISFETCH completed approximately 3.5 times faster.
- NISFETCH used approximately 52% less memory.
- The average startup-time difference was approximately 26.6 milliseconds.

### 10.3. Debian KVM Benchmark

Additional measurements were performed on a Debian virtual machine configured with **one virtual CPU core**.

The following commands were compared:

```bash
nisfetch --no-logo --no-color
```

```bash
fastfetch --logo none --pipe
```

#### Results

| Benchmark | NISFETCH | Fastfetch | Relative speed |
|---|---:|---:|---:|
| Warm application cache, 100 runs | **3.3 ms** | 7.7 ms | 2.33× |
| Cleared XDG cache, 100 runs | **4.1 ms** | 8.1 ms | 1.96× |

The cleared-XDG-cache test removed files from a dedicated temporary `XDG_CACHE_HOME` directory before each execution.

It did not clear the Linux kernel page cache or necessarily reset persistent application state.

### 10.4. Benchmark Summary

| Environment | NISFETCH | Fastfetch |
|---|---:|---:|
| Arch Linux — warm | **2.0 ms** | 6.0 ms |
| Arch Linux — dropped filesystem cache | **10.5 ms** | 37.1 ms |
| Debian KVM — warm | **3.3 ms** | 7.7 ms |
| Debian KVM — cleared XDG cache | **4.1 ms** | 8.1 ms |

### 10.5. Benchmark Limitations

Benchmark results depend on:

- CPU architecture and clock frequency.
- Storage performance.
- Background system activity.
- Operating system configuration.
- Application versions.
- Enabled modules.
- Terminal environment.
- Cache state.

The default configurations of NISFETCH and Fastfetch may not collect identical information.

For a strict comparison of individual collection operations, equivalent module sets should be tested separately.

**These results demonstrate performance under the measured conditions. They are not a guarantee that NISFETCH will outperform Fastfetch on every system.**

---

## 11. Architecture and Performance Optimizations

NISFETCH is implemented in C using operating system interfaces to retrieve system information.

Its performance improvements have focused on reducing unnecessary work.

### Optimized System Detection

Development has included optimization of:

- Package counting.
- Font detection.
- Shell version detection.
- GPU discovery.
- Display enumeration.
- Filesystem scanning.
- Repeated subprocess execution.
- Repeated system file access.

### Adaptive Hardware Detection

Hardware detection paths adapt to the execution environment.

For example, the same detection procedure may not be appropriate for a physical desktop, an SSH session, and a KVM virtual machine.

### Caching

Certain expensive system information queries can benefit from caching.

NISFETCH may use validated persistent information when appropriate, particularly for package classification.

When conducting benchmarks, cache state must be considered.

Clearing `XDG_CACHE_HOME` does not necessarily remove data stored under `XDG_STATE_HOME`.

### Profiling

The built-in profiling option can help identify expensive operations:

```bash
nisfetch --profile-deep
```

External profiling tools can be used alongside NISFETCH to investigate latency and memory consumption.

---

## 12. Automatic Startup

NISFETCH can be displayed automatically when opening an interactive terminal.

### Bash

Add the following to `~/.bashrc`:

```bash
if [[ $- == *i* ]] \
   && command -v nisfetch >/dev/null 2>&1; then
    nisfetch
fi
```

To avoid repeated output from nested Bash sessions:

```bash
if [[ $- == *i* ]] \
   && [[ -z "${NISFETCH_SHOWN:-}" ]] \
   && command -v nisfetch >/dev/null 2>&1; then
    export NISFETCH_SHOWN=1
    nisfetch
fi
```

These examples are intended for Bash and should not be copied directly into unrelated shell configuration formats.

### Kitty

Kitty does not require special modifications to display regular NISFETCH output.

When Bash is the configured shell, the `~/.bashrc` approach works normally.

### SSH

NISFETCH can also be installed on a remote Linux server.

Example:

```bash
ssh user@server
nisfetch
```

The program displays information about the remote system on which it executes.

---

## 13. Troubleshooting

### Command Not Found

Check:

```bash
command -v nisfetch
```

If needed:

```bash
export PATH="$HOME/.local/bin:$PATH"
hash -r
```

### Incorrect Version

Check:

```bash
type -a nisfetch
nisfetch --version
```

Multiple installations may exist in different locations.

### Compilation Failure

Confirm that a C compiler and the required development libraries are installed.

For Arch Linux:

```bash
sudo pacman -S --needed \
  base-devel libpng giflib zlib
```

For Debian/Ubuntu:

```bash
sudo apt install \
  build-essential libpng-dev libgif-dev zlib1g-dev
```

### GPU Information Is Missing

Inspect the available graphics devices:

```bash
lspci | grep -Ei 'vga|3d|display'
```

Inspect DRM devices:

```bash
ls /sys/class/drm/
```

Virtual machines may not expose physical graphics hardware directly.

### Display Refresh Rate Is Missing

List DRM interfaces:

```bash
ls /sys/class/drm/
```

Inspect supported display modes:

```bash
cat /sys/class/drm/card*-*/modes 2>/dev/null
```

Note that supported modes do not necessarily indicate the active refresh rate.

### Image Decoding Error

Inspect the file:

```bash
file "$HOME/Pictures/image.png"
```

With ImageMagick installed, inspect it using the `identify` utility supplied by your version:

```bash
identify "$HOME/Pictures/image.png"
```

Check supported image formats, dimensions, permissions, and terminal compatibility.

### Unexpectedly Slow Execution

Run:

```bash
nisfetch --profile-deep
```

Then measure execution time:

```bash
hyperfine --shell=none \
  --warmup 20 \
  --runs 100 \
  'nisfetch --no-logo --no-color'
```

---

## 14. Updating NISFETCH

To update an installation obtained from GitHub:

```bash
cd nisvefetch
git pull --ff-only
sh install.sh
```

The installer builds the current source code and installs it into the configured destination.

Existing destination binaries are backed up when applicable.

Users maintaining customized versions should test updates in a separate environment before replacing their installed executable.

### Verify an Update

```bash
nisfetch --version
```

For detailed performance verification:

```bash
nisfetch --profile-deep
```

---

## 15. Development History

### NISFETCH 3.10.x

Focused on adaptive system detection, Debian compatibility, and improved headless support.

### NISFETCH 3.11.x

Introduced expanded virtualization-aware detection, including virtual graphics adapters and hypervisor information.

### NISFETCH 3.12.x

Improved active DRM/KMS display detection, refresh-rate accuracy, and the original full-size Tux presentation.

### NISFETCH 3.13.0–3.13.8

Focused on runtime performance, caching, package detection, desktop probing, and profiling.

### NISFETCH 3.13.9–3.13.11

Extended image handling and improved support for optional image decoding capabilities.

### NISFETCH 3.13.11 FINAL

Consolidated the improvements developed throughout the 3.13 series, with emphasis on:

- Low execution latency.
- Minimal memory overhead.
- System information accuracy.
- Linux compatibility.
- Virtualization support.
- Configurable output.
- Image handling.
- Detailed profiling.

---

## 16. Open Source and Contributions

NISFETCH is distributed under the **MIT License**.

The source code is publicly available for inspection, modification, redistribution, and contribution under the terms of that license.

Contributions are welcome.

Potential areas of improvement include:

- Hardware detection accuracy.
- Additional Linux distribution support.
- Virtualization compatibility.
- Performance improvements.
- Additional image format support.
- Configuration improvements.
- Bug fixes.
- Documentation.
- Automated tests.

### Reporting Issues

When reporting a problem, please provide:

- NISFETCH version.
- Operating system and version.
- Relevant terminal environment.
- Command used.
- Expected behavior.
- Actual behavior.
- Error output, when available.

For performance-related issues, include a reproducible benchmark command and the relevant system configuration.

### Contributing Code

A typical contribution workflow:

```bash
git clone https://github.com/Nisve051/nisvefetch.git
cd nisvefetch

git switch -c feature/my-improvement
```

Make the necessary changes, test them locally, and open a Pull Request.

Contributions should preserve compatibility and avoid unnecessary performance regressions.

Please ensure that any submitted code can legally be distributed under the project's licensing terms.

---

## 17. License

NISFETCH is licensed under the MIT License.

Copyright (c) 2026 Nisve.

The license permits use, copying, modification, distribution, sublicensing, and commercial use, subject to the conditions described in the `LICENSE` file.

See [LICENSE](LICENSE) for the complete legal text.

---

## 18. Acknowledgments

NISFETCH was inspired by the ecosystem of open-source system information utilities, especially Fastfetch.

I respect the work of the developers who have contributed to Linux, terminal emulators, hardware detection libraries, and system diagnostics.

NISFETCH remains an independently developed project with its own implementation, design decisions, and development history.

---

## 19. Final Notes

NISFETCH is a project built around the idea that detailed system information does not need to come at the cost of performance.

My goal is to create a utility that combines:

- Fast startup.
- Low memory usage.
- Extensive system information.
- Reliable hardware detection.
- Practical customization.
- Cross-distribution compatibility.
- Open and accessible source code.

The performance benchmarks included in this documentation are based on real measurements from my development and testing environments.

I intend to continue improving NISFETCH while preserving its original identity, efficiency, and functionality.

**Project:** NISFETCH  
**Current version:** 3.13.11 FINAL  
**Source code:** https://github.com/Nisve051/nisvefetch  
**License:** MIT

---

# Made By Nisve
