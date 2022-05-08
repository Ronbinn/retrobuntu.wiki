## Compile a 15khz patched kernel
Install needed packages and dependencies.
```
apt-get install build-essential fakeroot atool dwarves
apt build-dep linux
```

Download kernel and patches from https://github.com/D0023R/linux_kernel_15khz
```
wget https://kernel.org/pub/linux/kernel/v5.x/linux-5.10.7.tar.gz 
wget https://github.com/D0023R/linux_kernel_15khz/raw/master/linux-5.10/01_linux_15khz.diff
wget https://github.com/D0023R/linux_kernel_15khz/raw/master/linux-5.10/02_linux_15khz_interlaced_mode_fix.diff
```

Extract kernel sources and change dir.
```
aunpack linux-5.10.7.tar.gz
cd linux-5.10.7
```

Apply the patches.
```
patch -p1 < ../01_linux_15khz.diff
patch -p1 < ../02_linux_15khz_interlaced_mode_fix.diff
```

Copy system's kernel configuration and compile. It's also possible to get the configuration file from a [ubuntu official kernel](https://kernel.ubuntu.com/~kernel-ppa/mainline/?C=N;O=D) (inside linux-modules deb file).
```
cp /boot/config-5.10.0-1-amd64 .config
make clean
make deb-pkg
```
See [here](https://unix.stackexchange.com/questions/293642/attempting-to-compile-kernel-yields-a-certification-error) for certificate errors.

Install
```
dpkg -i linux-image-5.10.7_5.10.7-1_amd64.deb
dpkg -i linux-headers-5.10.7_5.10.7-1_amd64.deb
dpkg -i linux-libc-dev_5.10.7-1_amd64.deb
```
Info based on https://kernel-team.pages.debian.net/kernel-handbook/ch-common-tasks.html#s-kernel-org-package

## Install my precompiled kernel
Alternativelly you can download and install these packages, patched and compiled from me. I've uploaded them to dropbox

https://www.dropbox.com/sh/4o5wwbywu90uybk/AABH3aCCi6ZmkZfySPQ7fX4ba?dl=0
```
wget "https://www.dropbox.com/s/sgjou506ja2p9pf/linux-image-5.15.15_5.15.15-1_amd64.deb?dl=1" -O linux-image.deb
wget "https://www.dropbox.com/s/gq7n2qwt67wp532/linux-headers-5.15.15_5.15.15-1_amd64.deb?dl=1" -O linux-headers.deb
wget "https://www.dropbox.com/s/ln0n1if37wfbvlb/linux-libc-dev_5.15.15-1_amd64.deb?dl=1" -O linux-libc.deb
dpkg -i linux-image.deb
dpkg -i linux-headers.deb
dpkg -i linux-libc.deb
```

## Modify boot parameters
By default debian and ubuntu installer uses grub so we need to edit /etc/default/grub file.
```
GRUB_CMDLINE_LINUX_DEFAULT="vga=0x311 video=VGA-1:640x480iec"'
```
I'm using VGA output. Check all the outputs with 
```
for p in /sys/class/drm/*/status; do con=${p%/status}; echo -n "${con#*/card?-}: "; cat $p; done
```
Run 'update-grub' command and poweroff.

Next time system will boot in 15khz mode, so it must be connected to a tv, not a monitor.
