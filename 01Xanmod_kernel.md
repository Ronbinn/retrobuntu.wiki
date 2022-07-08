## Compile it yourself
Install compilation dependencies
```
apt-get install build-essential fakeroot atool dwarves atool zstd
apt build-dep linux
```

Download sources and config file
```
wget "https://github.com/xanmod/linux/archive/5.15.53-xanmod1.tar.gz"
wget "https://github.com/xanmod/linux/raw/5.15/CONFIGS/xanmod/gcc/config"
```
Download kernel patches
```
wget "https://raw.githubusercontent.com/substring/packages/master/package/linux/dcn1_interlace.diff" -O "01_dcn1_interlace.diff"
wget "https://raw.githubusercontent.com/substring/packages/master/package/linux/01_linux_15khz.diff" -O "02_linux_15khz.diff"
wget "https://raw.githubusercontent.com/substring/packages/master/package/linux/02_linux_15khz_interlaced_mode_fix_new.diff" -O "03_linux_15khz_interlaced_mode_fix_new.diff"
wget "https://raw.githubusercontent.com/substring/packages/master/package/linux/kms-user-modes.patch" -O "04_kms_user_modes.patch"
```

Extract sources
```
aunpack 5.15.53-xanmod1.tar.gz
```

Patch sources
```
cd linux-5.15.53-xanmod1
patch -p1 < ../01_dcn1_interlace.diff
patch -p1 < ../02_linux_15khz.diff
patch -p1 < ../03_linux_15khz_interlaced_mode_fix_new.diff
patch -p1 < ../04_kms_user_modes.patch
```

Copy configuration file and compile
```
cp ../config .config
make clean
make deb-pkg
```

## Install my precompiled kernel
Alternativelly you can download and install these packages, patched and compiled from me. I've uploaded them to dropbox

https://www.dropbox.com/sh/4o5wwbywu90uybk/AABH3aCCi6ZmkZfySPQ7fX4ba?dl=0
```
wget "https://www.dropbox.com/s/xff6k28x67cyl7z/linux-image-5.15.53-xanmod1_5.15.53-xanmod1-1_amd64.deb?dl=1" -O linux-image.deb
wget "https://www.dropbox.com/s/ql8otgl4xjn0scg/linux-headers-5.15.53-xanmod1_5.15.53-xanmod1-1_amd64.deb?dl=1" -O linux-headers.deb
wget "https://www.dropbox.com/s/evf4nuyxjct5fgr/linux-libc-dev_5.15.53-xanmod1-1_amd64.deb?dl=1" -O linux-libc.deb
dpkg -i linux-image.deb
dpkg -i linux-headers.deb
dpkg -i linux-libc.deb
```
