Install retroarch
```
apt-get install retroarch
```

Now delete the original `/etc/retroarch.cfg` file with this
```
menu_driver = "rgui"
video_fullscreen = "true"
video_smooth = "false"
menu_show_advanced_settings = "true"
##crt_switch_resolution  -->  0=no 1=15khz 2=31khz
crt_switch_resolution = "1"
##crt_switch_resolution_super  -->  0=native 1=dynamic
crt_switch_resolution_super = "0"
rgui_browser_directory = "~"
```

If using an itel card we must use super resolutions so change the last line
```
menu_driver = "rgui"
video_fullscreen = "true"
video_smooth = "false"
menu_show_advanced_settings = "true"
##crt_switch_resolution  -->  0=no 1=15khz 2=31khz
crt_switch_resolution = "1"
##crt_switch_resolution_super  -->  0=native 1=dynamic
crt_switch_resolution_super = "2560"
rgui_browser_directory = "~"
```

When retroarch exits sets a 704x480 resolution for the desktop. I don't like it so I use my own script which calls retroarch and then restores the original resolution. This is for intel only.
```
#!/bin/sh
OUT=`xrandr | grep " connected" | awk 'FNR == 1 {print $1}'`
retroarch
xrandr --output $OUT --mode 1280x480i
```