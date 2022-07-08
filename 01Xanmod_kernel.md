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
