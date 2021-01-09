[emu4crt](https://github.com/emu4crt/files) is a Mednafen emulator mod intended to be used on a system connected to a CRT screen, typically a 15kHz TV or an arcade monitor.
Donwload the latest mednafen source code and the emu4crt patch.
```
wget https://raw.githubusercontent.com/emu4crt/files/master/patches/mednafen-1.26.0-emu4crt-A13.patch
wget https://mednafen.github.io/releases/files/mednafen-1.26.0.tar.xz
```
Extract the source code and apply the patch
```
aunpack mednafen-1.26.0.tar.xz
patch -p0 < mednafen-1.26.0-emu4crt-A13.patch
```
Change directory an compile
```
cd mednafen
./configure
make
make install
```