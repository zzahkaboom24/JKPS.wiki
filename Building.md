# Prerequisites
## Windows
- Install [MSYS2](https://www.msys2.org/), then open the MSYS2 UCRT64 shell and run:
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
HOME_DIR=$(cygpath -m ~)
```
## Linux [Fedora 44]
```
HOME_DIR=$HOME
```
**All commands below are run in the MSYS2 MinGW64 shell on Windows, or a regular terminal on Linux.**
```
git clone https://github.com/SFML/SFML.git "$HOME_DIR/SFML"
cmake -S "$HOME_DIR/SFML" -B "$HOME_DIR/SFML/build" \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_INSTALL_PREFIX="$HOME_DIR/SFML/install" \
    -DSFML_BUILD_EXAMPLES=OFF
cmake --build "$HOME_DIR/SFML/build" -j$(nproc)
cmake --install "$HOME_DIR/SFML/build"
```
# Clone JKPS
```
git clone https://github.com/zzahkaboom24/JKPS.git --branch main-sfml3 "$HOME_DIR/JKPS"
```
# Configure
```
SFML_CMAKE=$(find "$HOME_DIR/SFML/install" -name "SFMLConfig.cmake" -printf "%h")
cmake -S "$HOME_DIR/JKPS" -B "$HOME_DIR/JKPS/build" \
    -DCMAKE_BUILD_TYPE=Release \
    -DSFML_DIR="$SFML_CMAKE" \
    -DSFML_STATIC_LIBRARIES=ON \
    -DCMAKE_EXE_LINKER_FLAGS="-static-libgcc -static-libstdc++ -Wl,-Bstatic,--whole-archive -lwinpthread -Wl,-Bdynamic,--no-whole-archive"
```
# Build
```
cmake --build "$HOME_DIR/JKPS/build" -j$(nproc)
```
The binary is at ~/JKPS/build/JKPS (Linux) or ~/JKPS/build/JKPS.exe (Windows).
# Notes
- Static linking is used, so the binary is fully self-contained and does not require SFML to be installed on the target machine.
- On Linux, X11 is required. Wayland is supported via XWayland.
- The config file JKPS.cfg is read from the working directory the binary is launched from.