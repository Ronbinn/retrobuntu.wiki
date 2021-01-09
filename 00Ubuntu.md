Download the [mini pxe iso](http://archive.ubuntu.com/ubuntu/dists/focal/main/installer-amd64/current/legacy-images/netboot/mini.iso) and create a usb installation media (there are a lot of tools for this, [balena etcher](https://www.balena.io/etcher/) for example).

Boot your pc from the pendrive and select the first option (Install)
![](https://raw.githubusercontent.com/wiki/Ronbinn/retrobuntu/Ubuntuinstaller01.png)

Installation is pretty straightforward. Just select the default options till the "Software selection" screen. Uncheck every option (with spacebar) and accept.
![](https://raw.githubusercontent.com/wiki/Ronbinn/retrobuntu/Ubuntuinstaller02.png)

After finishing the installation, reboot and you'll get a black screen. That's because the system is trying to show a graphical front-end but we haven't installed any.

### So after reboot press Ctrl+Alt+F2 and you'll get this screen
![](https://raw.githubusercontent.com/wiki/Ronbinn/retrobuntu/Ubuntuinstaller03.png)

Now go back to the [first page](https://github.com/Ronbinn/retrobuntu) and use ansible to configure everything. Or continue with the next step of the wiki: [Install XFCE desktop](https://github.com/Ronbinn/retrobuntu/wiki/00Xfce)
