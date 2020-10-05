Building on NixOS can be a bit different. Here's an example `shell.nix`:
```nix
with import <nixpkgs> {};

stdenv.mkDerivation rec {
  name = "river-environment";

  buildInputs = with pkgs; [
    zig
    wayland
    wayland-protocols
    wlroots
    libxkbcommon
    libudev
    libevdev
    xorg.libX11
    pixman
    libGL
  ];
  nativeBuildInputs = with pkgs; [ pkgconfig ];
}
```