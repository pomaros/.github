# PomAROS

**AROS on Apple Silicon Macs.** [AROS](https://github.com/aros-development-team/AROS) is an open-source operating system in the AmigaOS tradition. PomAROS brings it to ARM64 Macs: in a macOS window, in a virtual machine, and directly on the hardware.

The work is split into small repositories. This page says what each one is and how they fit together. The project site is [pomaros.com](https://pomaros.com).

## How it fits together

```mermaid
flowchart TB
    apps["Applications<br/>Zed, Ferail, Chromium"]
    win["Windows programs<br/>wincompat-aros, wine-aros, box64-aros"]
    tools["Toolkits and system add-ons<br/>rust-aros, gpui-aros, apkg-fusion, file systems, VPN"]
    core["aros-core<br/>the shared operating system"]
    hosted["pomaros-hosted<br/>a macOS application"]
    vm["pomaros-vm<br/>Apple virtual machine"]
    qemu["pomaros-qemu<br/>QEMU virtual machine"]
    native["pomaros-native<br/>no macOS underneath"]

    apps --> tools --> core
    win --> core
    core --> hosted
    core --> vm
    core --> qemu
    core --> native
```

1. **One operating system.** [aros-core](https://github.com/pomaros/aros-core) holds the AROS sources that everything else uses. It is a fork of AROS with [our own additions](#how-it-differs-from-official-aros).
2. **Four ways to run it.** Each product adds only what its environment needs, and records the exact version of aros-core it is built from.
3. **Software on top.** Toolkits, applications and add-ons are ordinary AROS programs in their own repositories.

## Ways to run AROS

| Repository | How AROS runs | Who drives the hardware |
| --- | --- | --- |
| [pomaros-hosted](https://github.com/pomaros/pomaros-hosted) | As a macOS application, in a window | macOS. Files, clipboard and sound go through bridges to the Mac |
| [pomaros-vm](https://github.com/pomaros/pomaros-vm) | In a virtual machine, with Apple's Virtualization.framework | AROS, on virtual devices. Files and clipboard are shared with the Mac |
| [pomaros-qemu](https://github.com/pomaros/pomaros-qemu) | In a QEMU virtual machine | AROS, on virtual devices. No file or clipboard sharing |
| pomaros-native (opening later) | Directly on the Mac, without macOS or Linux | AROS, with drivers for Apple hardware. The reference machine is the MacBook Air M1 |

| Hosted | VM | QEMU |
| --- | --- | --- |
| [![PomAROS Hosted desktop](https://raw.githubusercontent.com/pomaros/pomaros-hosted/main/docs/images/pomaros-hosted.png)](https://github.com/pomaros/pomaros-hosted) | [![PomAROS VM desktop](https://raw.githubusercontent.com/pomaros/pomaros-vm/main/docs/images/pomaros-vm.png)](https://github.com/pomaros/pomaros-vm) | [![PomAROS QEMU desktop](https://raw.githubusercontent.com/pomaros/pomaros-qemu/main/docs/images/pomaros-qemu.png)](https://github.com/pomaros/pomaros-qemu) |

New here? Start with Hosted or VM.

The native version owes a great deal to [Asahi Linux](https://asahilinux.org/): its GPU driver is theirs, adapted to AROS, and most other drivers rely on what they documented about Apple hardware.

## Native AROS on Apple hardware

**MacBook Air M1: promising, but barely tested.** AROS starts from the internal disk and brings up its desktop. Keyboard, trackpad, Wi-Fi, sound and graphics on the GPU work, and so do Zed, Ferail and Chromium. All of this has been seen on one machine, in the hands of its developers. Other M1 Macs are untested. Expect faults, and do not trust it with data you cannot lose.

**MacBook Air M5: under way.** It uses the same kernel as the M1, with a separate description of the machine. The boot entry and the disk driver are being prepared and checked. AROS has not started on that Mac yet.

## How it differs from official AROS

aros-core is not a mirror of [official AROS](https://github.com/aros-development-team/AROS). We merge the official sources from time to time, so it can be behind them, and it contains work that official AROS does not have:

- **Kernel**: running on several processor cores, starting and switching tasks, memory management, and speed.
- **POSIX layer**: threads, starting programs, files and sockets, so that large programs from other systems run.
- **Rust**: a [toolchain for AROS](https://github.com/pomaros/rust-aros) that uses the official compiler.

A program built for PomAROS may therefore not run on another AROS system. If something fails here, report it here first, not to the AROS team. Dozens of our changes have already been accepted into official AROS, and we keep proposing those that are useful to everyone.

## Applications

| Repository | What it is |
| --- | --- |
| [zed](https://github.com/pomaros/zed/tree/aros) | The Zed code editor, ported to AROS (branch `aros`) |
| [Ferail](https://github.com/jonx/Ferail) | A file manager for macOS, Windows, Linux and AROS |
| [chromium-aarch64](https://github.com/pomaros/chromium-aarch64) | Chromium 156 for AROS on ARM64, built on the port by [Terminills](https://github.com/terminills) |
| [xSysInfo](https://github.com/pomaros/xSysInfo) | A system information tool for Amiga systems, with an ARM64 port |

## Building blocks for applications

| Repository | What it is |
| --- | --- |
| [rust-aros](https://github.com/pomaros/rust-aros) | Rust programs for AROS, with the official, unmodified compiler |
| [gpui-aros](https://github.com/pomaros/gpui-aros) | The AROS side of GPUI, the interface framework that Zed and Ferail use |
| [gpui](https://github.com/pomaros/gpui), [gpui-kit](https://github.com/pomaros/gpui-kit), [wgpu](https://github.com/pomaros/wgpu), [notify](https://github.com/pomaros/notify), [raw-window-handle](https://github.com/pomaros/raw-window-handle) | Forks of the Rust libraries these programs need, with their AROS changes |

## System add-ons

| Repository | What it is |
| --- | --- |
| [apkg-fusion](https://github.com/pomaros/apkg-fusion) | The package manager: installs, updates and removes software, with signed packages |
| [afsplus](https://github.com/jonx/afsplus) | AFS+, a 64-bit file system designed for AROS |
| [aros-extfat](https://github.com/jonx/aros-extfat) | Reads and writes exFAT disks |
| [aros-apfs](https://github.com/pomaros/aros-apfs) | Reads Apple's APFS volumes |
| [wireguard-aros](https://github.com/pomaros/wireguard-aros) | A WireGuard VPN client |

## Windows programs

An experiment to run Windows programs next to AROS ones. Simple ARM64 and x64 programs run; larger applications are still being worked on.

| Repository | Its part |
| --- | --- |
| [wincompat-aros](https://github.com/pomaros/wincompat-aros) | The whole: plan, the layer between Wine and AROS, tests and results |
| [wine-aros](https://github.com/pomaros/wine-aros) | The AROS changes to Wine, which provides the Windows functions |
| [box64-aros](https://github.com/pomaros/box64-aros) | The AROS changes to Box64, which translates x64 programs for ARM processors |

## State of the project

These are development projects, not finished releases. Each README gives the build steps, what has been tested and what does not work yet.

Bug reports and contributions are welcome in the repository they concern. If you are not sure which one, [aros-core](https://github.com/pomaros/aros-core) is a good place to ask.

[pomaros.com](https://pomaros.com) · [Support the project](https://pomaros.com/support/) · [jonx](https://github.com/jonx)
