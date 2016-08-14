### Server [Ubuntu 14.04]
```bash
> sudo apt-get install gnome-panel gnome-settings-daemon metacity nautilus gnome-terminal
> sudo apt-get install vnc4server
> vncserver :1
# here, input the password
> vncserver -kill :1
> cat >~/.vnc/xstartup <<EOF
#!/bin/sh

export XKL_XMODMAP_DISABLE=1
unset SESSION_MANAGER
unset DBUS_SESSION_BUS_ADDRESS

[ -x /etc/vnc/xstartup ] && exec /etc/vnc/xstartup
[ -r $HOME/.Xresources ] && xrdb $HOME/.Xresources
xsetroot -solid grey
vncconfig -iconic &

gnome-panel &
gnome-settings-daemon &
metacity &
nautilus &
gnome-terminal &
EOF
# call this line each time when connect required
> vncserver :1
```


### Client [MacOS]
```bash
> brew install Caskroom/cask/real-vnc
# password required
> /Applications/RealVNC/VNC\ Viewer.app/Contents/MacOS/vncviewer
# or simple start by click icon at application
```
