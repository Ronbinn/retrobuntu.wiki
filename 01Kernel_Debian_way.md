## Compile a 15khz patched kernel
Add backports repositories and install latest longterm kernel (5.15 when I wrote this)

```
echo "deb http://deb.debian.org/debian bullseye-backports main" >> /etc/apt/sources.list
echo "deb-src http://deb.debian.org/debian bullseye-backports main" >> /etc/apt/sources.list
sed -i 's/main/main contrib non-free/g' /etc/apt/sources.list
apt-get update
apt-get install linux-image-5.15.0-0.bpo.3-amd64
```

Install needed packages and dependencies.
```
apt-get install build-essential fakeroot atool dwarves
apt build-dep linux
```

Download kernel sources from debian repository and kernel patches from [groovyarcade](https://github.com/substring/packages/tree/master/package/linux)
```
apt-get install linux-source-5.15
cp /usr/src/linux-source-5.15.tar.xz .
wget "https://raw.githubusercontent.com/substring/packages/master/package/linux/dcn1_interlace.diff" -O "01_dcn1_interlace.diff"
wget "https://raw.githubusercontent.com/substring/packages/master/package/linux/01_linux_15khz.diff" -O "02_linux_15khz.diff"
wget "https://raw.githubusercontent.com/substring/packages/master/package/linux/02_linux_15khz_interlaced_mode_fix_new.diff" -O "03_linux_15khz_interlaced_mode_fix_new.diff"
wget "https://raw.githubusercontent.com/substring/packages/master/package/linux/kms-user-modes.patch" -O "04_kms_user_modes.patch"

```

Extract kernel sources and change dir.
```
aunpack linux-source-5.15.tar.xz
cd linux-source-5.15
```

Apply the patches.
```
patch -p1 < ../01_dcn1_interlace.diff
patch -p1 < ../02_linux_15khz.diff
patch -p1 < ../03_linux_15khz_interlaced_mode_fix_new.diff
patch -p1 < ../04_kms_user_modes.patch
```

Copy system's kernel configuration and compile. It's also possible to get the configuration file from a [ubuntu official kernel](https://kernel.ubuntu.com/~kernel-ppa/mainline/?C=N;O=D) (inside linux-modules deb file).
```
cp /boot/config-5.15.0-0.bpo.3-amd64 .config
sed -i 's/CONFIG_DRM_KMS_HELPER=m/CONFIG_DRM_KMS_HELPER=y/g' .config
make clean
make deb-pkg
```
See [here](https://unix.stackexchange.com/questions/293642/attempting-to-compile-kernel-yields-a-certification-error) for certificate errors.

Install
```
dpkg -i linux-headers-5.15.15_5.15.15-1_amd64.deb
dpkg -i linux-image-5.15.15_5.15.15-1_amd64.deb
dpkg -i linux-libc-dev_5.15.15-1_amd64.deb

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
Run 'update-grub' command and poweroff.

Next time system will boot in 15khz mode, so it must be connected to a tv, not a monitor.