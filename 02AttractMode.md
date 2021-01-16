[Attract mode](http://attractmode.org/) is a easy to use emulator front-end. I like it because it autodetects emulators installed on your system and configures them. It has a lot of [filtering options](https://github.com/mickelson/attract/wiki/Example-filters), so It's perfect for MAME.

There are some cool vertical themes for AM, like [this](http://forum.attractmode.org/index.php?topic=2120.0) or [this](http://forum.attractmode.org/index.php?topic=3387.0).

## Compile it yourself
Install compilation dependencies.
```
apt-get install libsfml-dev libavutil-dev libxft-dev libavcodec-dev libavformat-dev libswscale-dev libjpeg62-dev libopenal-dev libglu1-mesa-dev
```
Download and extract the source code from [their github](https://github.com/mickelson/attract).
```
wget https://github.com/mickelson/attract/archive/v2.6.1.tar.gz
aunpack v2.6.1.tar.gz
```
Change dir, compile and install.
```
cd attract-2.6.1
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