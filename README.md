# Dreamcast Linux

Dreamcast Linux is a full Linux distribution for the Sega Dreamcast, with a Docker-based build environment for producing a minimal bootable Dreamcast Linux system.

## Screenshots

| Shell | X | Doom |
|:---:|:---:|:---:|
| <img src="docs/assets/pictures/booted.jpeg" width="380"> | <img src="docs/assets/pictures/jwm-htop.png" width="380"> | <img src="docs/assets/pictures/doom.png" width="380"> |
| Booted to the shell with flashfetch info | Running X | Yes, it's running Doom |

Try Dreamcast Linux emulated in your browser: https://dreamcast-linux.pages.dev/

See the [latest release](https://github.com/foxdrodd/dreamcast-linux/releases/latest) for the available bootable CDI images:
- `base-busybox`: kernel + initrd with a minimal BusyBox shell, supporting NFS, GD-ROM mounts, and more
- `with-userland`: full system with about 140 packages on GD-ROM, mounted via overlayfs. Available as musl or uclibc builds.
- `userland`: contains only the userland files
- `kernel-boot.bin`: plain executable, that can be loaded with `dcload-serial`
- `1ST_READ.BIN`: scrambled executable, that can be used to burn a custom CD

The CDI images in comparison:

| CDI image | libc | Root filesystem | Packages | X11 | Native gcc | Doom |
| --------- | ---- | --------------- | -------- | :---: | :---: | :---: |
| `linux-<ver>-with-userland-muslX.cdi` | musl | GD-ROM (iso9660) + writable overlayfs | ~160 | :heavy_check_mark: TinyX (`Xfbdev`), JWM | :heavy_check_mark: | :heavy_check_mark: |
| `linux-<ver>-with-userland-musl.cdi` | musl | GD-ROM (iso9660) + writable overlayfs | ~155 | :x: | :heavy_check_mark: | :heavy_check_mark: |
| `linux-<ver>-with-userland-uclibc.cdi` | uClibc | GD-ROM (iso9660) + writable overlayfs | ~150 | :x: | :x: | :heavy_check_mark: |
| `linux-<ver>-base-busybox.cdi` | - | BusyBox 1.37.0 initramfs in RAM | BusyBox only | :x: | :x: | :x: |

All images share the same kernel. The `with-userland` variants boot a tiny initramfs whose init mounts the GD-ROM, stacks an overlay on top and chroots into it, so changes are writable but lost on reboot.

The image already includes a usable and up-to-date software stack, but application coverage, graphical interfaces, memory usage, and build reproducibility still need work. The patches are currently applied manually.

[It is actually tested on real hardware](https://github.com/foxdrodd/dc-hacking/blob/main/linux-on-dreamcast/linux-booting-dmesg.md). 

Tested Devices, feel free to add PR to add your test device:

| Medium | Revision                 | Works                  | Description |
| ------ | --------------------- | ---------------------- | -----------
| GDEMU, dcload-serial, dcload-ip  | HKT-3030, PAL E, Rev. 1 | :heavy_check_mark: Yes | framebuffer, serial console, network, VMU, gdrom |
| GDROM, dcload-serial  | HKT-3000, NTSC J, Ugo Denshi 670-14071E | :heavy_check_mark: Yes | framebuffer, serial console, network, VMU, gdrom  |
| GDROM, dcload-serial  | HKT-3020, NTSC U, Rev. 1 (670-14081B) | :heavy_check_mark: Yes | framebuffer, serial console, network, VMU, gdrom   |
| GDEMU  | HKT-3020, NTSC U, Rev. 1 (670-14081M) | :heavy_check_mark: Yes | framebuffer, serial console, network, VMU, gdrom |
| GDEMU  | HKT-3020, NTSC U, Rev. 1 (670-14081K) | ❓ | possible working, previous hang at sega screen  |
| CDI | GXemul 0.7.0+dfsg |  :x: No | `[ exception 0x160, pc=0x8c4abede vaddr=0x00000000  ]` see [gxemul-analyze.txt](debuggings/gxemul-analyze.txt) |
| CDI | lxdream 0.9.1 |  :x: No | stays at sega screen, with memset/memcpy sh4-specifics removed, boots to console, but no interaction possible see [lxdream-analyze.txt](debuggings/lxdream-analyze.txt) |
| CDI | flycast 2.6 |  :x: No | stays at sega screen, see [flycast-analyze.txt](debuggings/flycast-analyze.txt)   |
| CDI | redream 1.5.0 |  :x: No | [redream-analyze.txt](debuggings/redream-analyze.txt) |
| CDI | Deecy |  :heavy_check_mark: kinda | Boots fully with "Full MMU Emulation", but no shell [deecy-analyze.txt](debuggings/deecy-analyze.md) |
| CDI | accucast |  :heavy_check_mark: kinda | Boots fully, but emulator has no keyboard support currently |
| CDI | qemu patched |  :heavy_check_mark: Yes | My custom [qemu](https://github.com/foxdrodd/qemu) boots with framebuffer, serial, network, VMU, GDROM, keyboard, mouse, [Wiki](https://github.com/foxdrodd/dreamcast-linux/wiki/QEMU-Support-for-Dreamcast) |


The boot loader (`kernel-boot.bin`, `scramble`) is built from [sh-boot](https://github.com/foxdrodd/sh-boot/), included as the git submodule `sh-boot/`. Clone with `git clone --recursive`, or run `git submodule update --init` in an existing checkout.

**ATTENTION:** You need to customize the `.dreamcast/src/linux-xx/arch/sh/Kconfig` to modify BOOT_LINK_OFFSET, the link address of the zipped kernel image. The boot ROM loads `1ST_READ.BIN` to 0x8c010000 and `kernel-boot.S` jumps to the zImage right there; the zImage then moves itself to its link address, so that has to lie above the decompressed kernel (depending on how big it is). In the example below, we chose 0x00600000 (0x8c600000).

```
config BOOT_LINK_OFFSET
        hex
        default "0x00210000" if SH_SHMIN
        default "0x00600000" if SH_DREAMCAST
        default "0x00810000" if SH_7780_SOLUTION_ENGINE
        default "0x009e0000" if SH_TITAN
        default "0x01800000" if SH_SDK7780
        default "0x02000000" if SH_EDOSK7760
        default "0x00800000"
        help
          This option allows you to set the link address offset of the zImage.
          This can be useful if you are on a board which has a small amount of
          memory.

```
I use kernel-integrated initramfs and not the sh-boot initrd. The path to the initramfs is defined in the kernel-config. (`CONFIG_INITRAMFS_SOURCE="/usr/src/dreamcast/initrd"
`)

## Apply patches

You need to apply the patches manually on the kernel tree.

## About

Creates a cross-compilation environment for the SH4 architecture using Docker. The `with-userland` variants are using additionally the T2 built sysroot.

## Links

* https://dreamcast-linux.pages.dev/
* https://github.com/foxdrodd/qemu
* https://github.com/foxdrodd/dc-hacking
* http://linuxdevices.org/running-linux-on-the-sega-dreamcast-a/
* https://github.com/foxdrodd/sh-boot/
* https://linuxdc.net
* https://linuxdc.net/assets/boot-7.3.1.mp4

## License

This source is licensed under MIT. See attached licenses for third party libraries included for more information.
