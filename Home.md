# Welcome to the river wiki!

Here you will find information, guides, tips and tricks that do not fit into the main documentation.

Feel free to contribute!

## FAQ
### How do I reload the configuration file?
You don't. The default river init is a shell script executing `riverctl` a bunch of times to configure river. If you want to change a setting, just run the corresponding `riverctl` command again with the updated value.

### My windows are not tiled!
You probably forgot to either run a layout generator or to configure the layout namespace of the output. River does not have any build in layouts and depends entirely on external programs to dynamically arrange views. If no layout generator is active for the current output, river will use simple (but decently powerful) floating window management.

As an example, this is how to use rivertile, the default layout generator, on the currently focused output:
```sh
setsid rivertile &
riverctl output-layout rivertile
```

Of course, you could also just enjoy river as a capable floating compositor, thanks to the `move`, `resize` and `snap` commands.

### How do I set a wallpaper?
River itself does not support displaying image. Instead you will have to use an external program, like for example [swaybg](https://github.com/swaywm/swaybg). You can imagine these wallpaper programs to be like image viewers that just run in the background (using the layer shell).

### River does not appear in my display managers session selector!
River does not ship with a session file because display managers are not officially supported.

You can however easily create your own river session file. Just create a file called `river.desktop` in `/usr/share/wayland-sessions/` with the following content:

```
[Desktop Entry]
Name=River
Comment=A dynamic tiling Wayland compositor
Exec=river
Type=Application
```

However note that not every display manager supports Wayland sessions.

### What are the minimum hardware requirements for running river?
River runs well on a ThinkPad X200 from 2008. Any newer hardware should be perfectly fine, as long as you don't use proprietary graphics drivers.