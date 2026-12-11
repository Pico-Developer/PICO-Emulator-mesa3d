# PICO Emulator Mesa3D

This repository contains the Mesa graphics sources used by PICO Emulator.
Mesa provides OpenGL and Vulkan implementations, including software renderers
such as llvmpipe and lavapipe. The drivers and rendering backends used by the
emulator depend on its build configuration.

## Part of the complete emulator

Mesa3D is a graphics dependency within the PICO Emulator source tree, checked
out at `external/mesa3d`. Start from the
[PICO Emulator manifest](https://github.com/Pico-Developer/PICO-Emulator-manifest)
to download the complete source and dependencies, follow the Linux, Windows
and macOS build instructions and find the emulator setup and usage guide.

The manifest assembles this repository with QEMU, AEMU, Gfxstream, common
prebuilt dependencies and the remaining Google/AOSP projects. Use that full
checkout when building PICO Emulator.

## Upstream documentation

The sources build on the
[Google/AOSP Mesa integration](https://android.googlesource.com/platform/external/mesa3d)
and [Mesa upstream](https://gitlab.freedesktop.org/mesa/mesa).

- [Original Mesa overview](README.rst)
- [Android/AOSP integration](README.aosp.md)
- [Android Emulator build integration](README.aemu.md)

These upstream documents describe Mesa and its integration workflows; the
manifest repository provides the complete PICO Emulator build entry point.

## Licenses

See the original [LICENSE](LICENSE), [license documentation](docs/license.rst)
and [license index](licenses/README.md). Components and individual files retain
their own copyright notices, license terms and exceptions. This introduction
does not relicense those sources.
