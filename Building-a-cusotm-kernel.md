## Very rough instructions

ok here's my very rough writeup of how I did this - it's almost 2am as of writing this so i'm sure there are some issues with it, if you try going through these steps and they don't work lmk and I can help troubleshoot. 

- install gcc version 5 for aarch64 - i'm on opensuse, so that was the `cross-aarch64-gcc5` package from the `devel:gcc` repo on OBS. if you use a newer version of gcc you'll get compiler errors
- make sure that the command `aarch64-*-gcc` in your PATH is the right version - for me, it only installed to `aarch64-suse-linux-gcc5` so I had to make a symlink to just `aarch64-suse-linux-gcc`
- in all of the below steps, replace the `aarch64-suse-linux-` prefix with whatever it is for your distro

- `git clone --depth 1 https://github.com/spsgsb/kernel-common && cd kernel-common`
- `make ARCH=arm64 CROSS_COMPILE=aarch64-suse-linux- superbird_evt_defconfig` - creates the kernel `.config` file
- `make ARCH=arm64 CROSS_COMPILE=aarch64-suse-linux- -j16 Image-dtb` - actually compiles the kernel, maybe change the `-j16` to reflect how many cores you have
- `make ARCH=arm64 CROSS_COMPILE=aarch64-suse-linux- superbird_evt_512.dtb` (if you want to recompile the dtb aka `device_tree.img`, i don't think it's actually necessary for this but including it anyway because it took way too long to figure out)
- `mkdir f_out`
- `cp arch/arm64/boot/Image f_out/kernel.img`
- `cp arch/arm64/boot/dts/amlogic/superbird_evt_512.dtb f_out/device_tree.img`

and to get the kernel actually running you can use `bishopdynamics/superbird-tool` repo - replace the `superbird.kernel.img` with your `f_out/kernel.img` and then run `sudo ./superbird_tool.py  --boot_adb_kernel a`. i disabled AVB and made it always boot out of slot A, idk if that is necessary but you might as well

if you want to build your own `initrd.img`, there are scripts for that in `frederic/superbird-bulkcmd`