Building on NixOS can be a bit different. This is the `default.nix` that worked for @bryanhonof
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
    xorg.libX11
    pixman
    libGL
  ];
  nativeBuildInputs = with pkgs; [ pkgconfig ];
}
```