Building on NixOS can be a bit different. Here's an example `shell.nix`:
```nix
with import <nixpkgs> {};
let wlroots_13 = (callPackage ./wlroots.nix {}); in
stdenv.mkDerivation rec {
  name = "river-environment";

  buildInputs = with pkgs; [
    wayland
    wayland-protocols
    libxkbcommon
    wlroots_13
    libudev
    libevdev
    xorg.libX11
    pixman
    libGL
  ];
  nativeBuildInputs = with pkgs; [ zig pkgconfig ];
}
```
where ``./wlroots.nix`` is [this file](https://github.com/NixOS/nixpkgs/blob/master/pkgs/development/libraries/wlroots/default.nix) (make sure it says version 0.13.0)

**NOTE**: You would need to follow nixos-unstable channel to build with wlroots 0.13.0