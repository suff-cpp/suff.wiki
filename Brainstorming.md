# Brainstorming

A possible MVP could do the following things:
- install build toolchain
- install `cmake`
- install an editor / IDE (`VSCode`, `Qt Creator`, `neovim`)
- install a cpp package manager (`conan`, `vcpkg`)
- install ninja
- install `clang-format` / `clang-tidy`
- run / build / install / deploy / lint / format a `cmake` project

There are many toolchains in the wild. 

Initially, the easiest thing would be to delegate the installation to underlying system tools.

1) On windows, install `choco` / `winget` and install the toolchain via choco.
2) On macOS, install `Xcode Command Line tools`
3) On Linux, install `gcc` / `build-essentials` via the distro package manager.