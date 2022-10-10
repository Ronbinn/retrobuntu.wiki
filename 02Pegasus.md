[Pegasus](https://pegasus-frontend.org/) is a easy to use emulator front-end. It has [multiple themes](https://pegasus-frontend.org/tools/themes/) and can be executed in kms.

## Compile it yourself
Install compilation dependencies.
```
apt install git build-essential qttools5-dev-tools qt5-qmake libsdl2-dev qtdeclarative5-dev qtmultimedia5-dev libqt5svg5-dev
```

Download the source code from [their github](https://github.com/mmatyas/pegasus-frontend).
```
git clone --recursive https://github.com/mmatyas/pegasus-frontend
```

Change dir, configure, compile and install.
```
cd pegasus-frontend
mkdir build && cd build
qmake .. USE_SDL_GAMEPAD=1 USE_SDL_POWER=1 INSTALL_BINDIR=/usr/bin
make
make install
```

After compiling, It's possible to create a deb file using [checkinstall](https://wiki.debian.org/CheckInstall).