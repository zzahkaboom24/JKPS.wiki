# Prerequisites
## Windows
- Install [MSYS2](https://www.msys2.org/), then open the MSYS2 MinGW64 shell and run:
  ```
  pacman -S --needed mingw-w64-ucrt-x86_64-gcc mingw-w64-ucrt-x86_64-cmake mingw-w64-ucrt-x86_64-make git
  ```
## Linux [Fedora 44]
- Install the following dependencies:
  ```
  sudo dnf install cmake gcc-c++ git \
    libX11-devel libXrandr-devel libXcursor-devel libXi-devel \
    libXfixes-devel libXrender-devel libGL-devel \
    systemd-devel mbedtls-devel libssh2-devel
  ```
# Build SFML 3+ from source
SFML 3+ is not yet in package repositories and must be built manually.

## Windows
```
git clone https://github.com/SFML/SFML.git "$(cygpath -m ~)/SFML"
cmake -S "$(cygpath -m ~)/SFML" -B "$(cygpath -m ~)/SFML/build" \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_INSTALL_PREFIX="$(cygpath -m ~)/SFML/install" \
    -DSFML_BUILD_EXAMPLES=OFF
cmake --build "$(cygpath -m ~)/SFML/build" -j$(nproc)
cmake --install "$(cygpath -m ~)/SFML/build"
```
## Linux [Fedora 44]
```
git clone https://github.com/SFML/SFML.git ~/SFML
cmake -S ~/SFML -B ~/SFML/build \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_INSTALL_PREFIX=~/SFML/install \
    -DSFML_BUILD_EXAMPLES=OFF
cmake --build ~/SFML/build -j$(nproc)
cmake --install ~/SFML/build
```
# Clone JKPS
```
git clone https://github.com/zzahkaboom24/JKPS.git --branch main-sfml3 ~/JKPS
```
# Configure
```
cmake -S ~/JKPS -B ~/JKPS/build \
    -DCMAKE_BUILD_TYPE=Release \
    -DSFML_DIR=~/SFML/install/lib64/cmake/SFML \
    -DSFML_STATIC_LIBRARIES=ON
```
# Build
```
cmake --build ~/JKPS/build -j$(nproc)
```
The binary is at ~/JKPS/build/JKPS (Linux) or ~/JKPS/build/JKPS.exe (Windows).
# Notes
- Static linking is used, so the binary is fully self-contained and does not require SFML to be installed on the target machine.
- On Linux, X11 is required. Wayland is supported via XWayland.
- The config file JKPS.cfg is read from the working directory the binary is launched from.