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

After compiling, It's possible to create a deb file using [checkinstall](https://wiki.debian.org/CheckInstall). That's how I created mine.

## Install my deb package
Alternatively you can download and install this package, compiled from me.
```
wget "https://www.dropbox.com/s/t6hgjya8ff1g92g/attractmode.deb?dl=1"
dpkg -i attractmode.deb
```
But you'll need to manually install it's dependencies.
```
apt-get install libjpeg62 libsfml-graphics2.5 libopenal1 libswscale5 libavformat58
```

## Configure it to autostart
Create a new file: `/etc/xdg/autostart/attract.desktop`
```
[Desktop Entry]
Version=1.0
Name=Attract-Mode
Comment=Emulator Frontend
Exec=/usr/local/bin/attract
Terminal=false
Type=Application
Categories=Game
```
It's possible to add an icon to the desktop file too, official attract mode icon can be found [here](http://forum.attractmode.org/index.php?topic=2576.0).