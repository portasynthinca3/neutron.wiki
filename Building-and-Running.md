So, you want to build and/or run this project. Great! You can do this in two ways:
1. Building and running yourself
2. Running a pre-built image
***
# Building and running yourself
1. Make sure you are using a Unix-compatible environment. Linux, BSD, MinGW, etc.
2. Install the following packages: `python3` `mtools` `gcc` `x86_64-w64-mingw32-gcc`; `qemu` `ovmf` (optional)
3. Clone the repository: `git clone https://github.com/portasynthinca3/neutron.git`
4. Enter the clone directory: `cd neutron`
5. Run the builder: `python3 builder.py`
6. The resulting image (`neutron.iso`) is inside the `build` directory
7. If you installed packages listed as "optional" in step 2, QEMU should automatically start, waiting for a `gdb` connection and/or to be unpaused. _You can configure the command that's being automatically run after a successful build in the `nbuild` file (for example, maybe you want to use another emulator)_\

You can see the example build process [here](https://asciinema.org/a/a4a5TOMq7oF6emDCOp734B1Of)
# Running a pre-built image
Download the latest .iso file from the "releases" section and use your favorite emulator or virtual machine! Some tips:
1. In VirtualBox, you need to tick the `Enable EFI (special OSs only)` box in the virtual machine settings
2. In QEMU, you need to specify the `-bios /usr/share/ovmf/x64/OVMF_CODE.fd` option
3. I don't think Bochs supports UEFI, so running Neutron in Bochs is not possible