The more information you give us the better chance you have of
getting help.

Which river version are you using:

    river -version

Also works for `riverctl` and `rivertile`, compare if all three
executable have the same version:

    riverctl -version
    rivertile -version

Use a debug build of river, debug build is the default of `zig`
if you don't use any `-Drelease-*` flags.

e.g.

```bash
# build river using:
zig build --prefix ~/.local

# instead of:
zig build -Drelease-safe --prefix ~/.local
```

The best and easier way to help you is if we can make the bug happen
on our system. So explain as precisely as possible how to reproduce
the bug if you can reproduce it.

Get a log like this:

    river -log-level debug >river.log 2>&1

Reproduce your problem and exit river.

If you want to get help at
[#river](https://web.libera.chat/?channels=#river) on irc.libera.chat,
use a pastebin service such as [0x0.st](https://0x0.st/),
[paste.sr.ht](https://paste.sr.ht/) or [paste.rs](https://paste.rs/)
to share your log.

Sometimes you will be asked for a log with Wayland events, in that
case launch river like so:

    WAYLAND_DEBUG=1 river >river.log 2>&1

Note that it produces a lot of line, so try to reproduces your bug
as quickly as possible and exit.

It also works for launching a program, e.g.

    WAYLAND_DEBUG=1 firefox >firefox.log 2>&1

If you have a problem with a particular software, let us know if it
is Wayland native or runs through `XWayland`
