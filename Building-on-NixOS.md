Building on NixOS can be a bit different. This is the `default.nix` that worked for @bryanhonof
```nix
with import <nixpkgs> {};
stdenv.mkDerivation rec {
	name = "river";
	buildInputs = [
		pkgs.zig
		pkgs.wayland
		pkgs.wayland-protocols
		pkgs.wlroots
		pkgs.libxkbcommon
		pkgs.pkg-config
		pkgs.libudev
		pkgs.libGL
		pkgs.xorg.libX11
		pkgs.pixman
	];
}
```