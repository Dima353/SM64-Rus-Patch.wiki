Install [devkitPro](https://github.com/devkitPro/installer/releases)

Run the MINGW64

pacman -Syuu
pacman -S git
pacman -S unzip make git mingw-w64-i686-gcc mingw-w64-x86_64-gcc mingw-w64-i686-glew mingw-w64-x86_64-glew mingw-w64-i686-SDL2 mingw-w64-i686-SDL mingw-w64-x86_64-SDL2 mingw-w64-x86_64-SDL python3
pacman -S devkitA64 dkp-toolchain-vars switch-dev libnx switch-tools switch-mesa switch-libdrm_nouveau switch-sdl2
Press Enter to install all

git clone --branch switch https://github.com/fgsfdsfgs/sm64ex.git
cd sm64ex
source $DEVKITPRO/switchvars.sh
git apply enhancements/60fps_ex.patch
make BETTERCAMERA=1 EXT_OPTIONS_MENU=1 -j4
There are additional options that can be enabled at compile time by appending them to the invocation, e.g. : make BETTERCAMERA=1 NODRAWINGDISTANCE=1 -j4

BETTERCAMERA: enables analog camera movement and the camera settings menu (default 0);

NODRAWINGDISTANCE: enables the "unlimited draw distance" patch (default 0; some gameplay-related discrepancies may occur);

EXT_OPTIONS_MENU: enables the extended options menu (default 1; press R in the pause menu to open it);

EXTERNAL_DATA: enables loading resources from external files (the ones in the folder; if you select this one, don't forget to copy that folder along with the NRO!).res

Before executing , if you wish, you can apply the 60 FPS patch:make