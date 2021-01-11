## Compile a 15khz patched kernel
Install needed packages and dependencies.
```
apt-get install build-essential fakeroot atool dwarves
apt build-dep linux
```

Download kernel and patches from https://github.com/D0023R/linux_kernel_15khz
```
wget https://kernel.org/pub/linux/kernel/v5.x/linux-5.9.16.tar.xz
wget https://raw.githubusercontent.com/D0023R/linux_kernel_15khz/master/linux-5.9/01_linux_15khz.diff
wget https://raw.githubusercontent.com/D0023R/linux_kernel_15khz/master/linux-5.9/02_linux_15khz_interlaced_mode_fix.diff
```

Extract kernel sources and change dir.
```
aunpack linux-5.9.16.tar.xz
cd linux-5.9.16
```

Apply the patches.
```
patch -p1 < ../01_linux_15khz.diff
patch -p1 < ../02_linux_15khz_interlaced_mode_fix.diff
```

Copy system's kernel configuration and compile. It's also possible to get the configuration file from a [ubuntu official kernel](https://kernel.ubuntu.com/~kernel-ppa/mainline/?C=N;O=D) (inside linux-modules deb file).
```
cp /boot/config-5.9.0-4-amd64 .config
make clean
make deb-pkg
```
Install
```
dpkg -i linux-image-5.9.16_5.9.16-1_amd64.deb
dpkg -i linux-headers-5.9.16_5.9.16-1_amd64.deb
dpkg -i linux-libc-dev_5.9.16-1_amd64.deb
```
Info based on https://kernel-team.pages.debian.net/kernel-handbook/ch-common-tasks.html#s-kernel-org-package

## Install my precompiled kernel
Alternativelly you can download and install these packages, patched and compiled from me. I've uploaded them to dropbox

https://www.dropbox.com/sh/4o5wwbywu90uybk/AABH3aCCi6ZmkZfySPQ7fX4ba?dl=0
```
wget "https://www.dropbox.com/s/bvpzpcqtji4aky4/linux-image-5.9.16_5.9.16-1_amd64.deb?dl=1"
wget "https://www.dropbox.com/s/gi6q03x6qfq2suj/linux-headers-5.9.16_5.9.16-1_amd64.deb?dl=1"
wget "https://www.dropbox.com/s/ghimievgzvliogw/linux-libc-dev_5.9.16-1_amd64.deb?dl=1"
dpkg -i linux-image-5.9.16_5.9.16-1_amd64.deb
dpkg -i linux-headers-5.9.16_5.9.16-1_amd64.deb
dpkg -i linux-libc-dev_5.9.16-1_amd64.deb
```

## Modify boot parameters
By default debian and ubuntu installer uses grub so we need to edit /etc/default/grub file. 
```
GRUB_CMDLINE_LINUX_DEFAULT="vga=0x311 video=VGA-1:640x480iec"'
```
Run 'update-grub' command and poweroff.

Next time system will boot in 15khz mode, so it must be connected to a tv, not a monitor.
