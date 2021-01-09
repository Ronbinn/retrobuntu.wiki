Install a minimal [ubuntu](https://github.com/Ronbinn/retrobuntu/wiki/00Ubuntu) or [debian](https://github.com/Ronbinn/retrobuntu/wiki/00Debian) server and login with your username and password (keep in mind that password won't be echoed, not even asterisks).

Now we have to to switch to the administrative account. In debian, use `su -` command and enter **root password**. In ubuntu, use `sudo su` command and enter **your user's password**. After that, run this command to install xfce
```
apt-get install --no-install-recommends xorg xserver-xorg-video-radeon sddm pulseaudio xfce4 mousepad network-manager-gnome tango-icon-theme dbus-x11 policykit-1-gnome
```
`apt-get` is a package manager, downloads and install packages. We use `--no-install-recommends` option, to install only the specified packages. This is what we are installing:
* `xorg`: graphic server
* `xserver-xorg-vide-radeon`: ati graphic cards driver
* `sddm`: a graphical login screen
* `pulseaudio`: audio server
* `xfce4`: a lightweight linux desktop 
* `mousepad`: a lightweight text editor (like microsoft's notepad)
* `network-manager-gnome`: a network manager (to connect to a wifi, for example)
* `tango-icon-theme`: some icons for our programs
* `dbus-x11` and `policykit-1-gnome`: to allow regular users do some admin tasks

now reboot
```
reboot
```
And you'll get this screen

<img src="https://raw.githubusercontent.com/wiki/Ronbinn/retrobuntu/sddm.png" width="500">

Enter your password. You'll see the XFCE desktop environment.

## Autologin
To enable autologin, press ALT+F2 and run `pkexec thunar`. Go to the `etc` folder and create a new one `sddm.conf.d`. Then create a new text document `autologin.conf` with this content
```
[Autologin]
User=yourusername
Session=xfce.desktop
```
<img src="https://raw.githubusercontent.com/wiki/Ronbinn/retrobuntu/autologin.png" width="500">

