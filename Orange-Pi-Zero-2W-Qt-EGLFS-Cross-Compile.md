# Orange Pi Zero 2W Qt EGLFS Cross Compile

### Hardware:
Host [PC/Laptop]: Ubuntu 22.04 x86_64 AMD/Intel machine (or virtual machine)<br>
Target [Orange Pi Zero 2W](http://www.orangepi.org/html/hardWare/computerAndMicrocontrollers/details/Orange-Pi-Zero-2W.html)<br>


### Software:
Toolchain: Raspberry Pi Cross Compile GCC 10.2.0<br>
Orange Pi Zero 2W bullseye server<br>

### Others:
Qt framework for Orange Pi Zero 2W will be install at host PC here:<br>
~/embedded/qt5.15.17OPiZ2W64EGLFS/<br>
Assumed Orange Pi's IP is 192.168.1.83

## Steps/Settings for Orange Pi Zero 2W
Orange Pi Zero 2W Debian bullseye server image, download page:<br>
https://drive.google.com/drive/folders/1cvPUtPOmGfOSxilAHUgq_UqZK5HmzH0t

Use this image:<br>
**Orangepizero2w_1.0.2_debian_bullseye_server_linux6.1.31.img**
<br>

Make bootable SD card by [Balena Etcher](https://etcher.balena.io/) with downloaded image from Orange Pi download page. Then insert to Orange Pi SD card slot and boot.<br>
After boot up, access Orange Pi by host Ubuntu PC terminal with following command:
```
ssh orangepi@192.168.1.83
```
Then input password: orangepi<br>

Create Orange Pi root password:
```
sudo su
passwd
# add your root password
exit
# exit ssh with Orange Pi
```
For more convenience to access Orange Pi with passwordless login, copy host pc ssh key to Orange Pi. This command run at Ubuntu PC:
```
ssh-keygen -t rsa
ssh-copy-id root@192.168.1.83
# input Orange Pi root password
```
Now you can login Orange Pi root without password.
```
ssh root@192.168.1.83
```

### To disable autologin in Orange Pi server image
```
nano /lib/systemd/system/getty@.service.d/override.conf
```
Change:
ExecStart=-/sbin/agetty --noissue --autologin orangepi %I $TERM

To:
ExecStart=-/sbin/agetty --noissue %I $TERM


Change Orange Pi repos to debian:
```
nano /etc/apt/sources.list
```
Then input password: orangepi<br>
Replace all content by nano text editor with the following:
```
deb http://deb.debian.org/debian bullseye main contrib non-free
deb-src http://deb.debian.org/debian bullseye main contrib non-free

deb http://deb.debian.org/debian bullseye-updates main contrib non-free
deb-src http://deb.debian.org/debian bullseye-updates main contrib non-free

deb http://deb.debian.org/debian bullseye-backports main contrib non-free
deb-src http://deb.debian.org/debian bullseye-backports main contrib non-free

deb http://security.debian.org/ bullseye-security main contrib non-free
deb-src http://security.debian.org/ bullseye-security main contrib non-free
```
ctrl-x to save<br>

Change docker repos
```
nano /etc/apt/sources.list.d/docker.list
```
Replace all with the following:
```
deb [arch=arm64] http://download.docker.com/linux/debian bullseye stable
```
ctrl-x to save<br>

Then update the Orange Pi Debian:
```
sudo apt update
sudo apt upgrade -y
reboot
```
After boot up, login Orange Pi with Ubuntu PC by terminal<br>
Install library for Qt:
```
apt build-dep libqt5gui5 -y

apt install -y libxcb1 libxcb1-dev libx11-xcb1 libx11-xcb-dev \
  libxcb-keysyms1 libxcb-keysyms1-dev libxcb-image0 libxcb-image0-dev \
  libxcb-shm0 libxcb-shm0-dev libxcb-icccm4 libxcb-icccm4-dev \
  libxcb-sync0-dev libxcb-render-util0 libxcb-render-util0-dev \
  libxcb-xfixes0-dev libxrender-dev libxcb-shape0-dev libxcb-randr0-dev \
  libxcb-glx0-dev rsync gdbserver zlib1g-dev libudev-dev libinput-dev \
  libxcb-xinerama0-dev libxcb-xinerama0 libts-dev

# OpenGL EGL support
apt install -y mesa-utils libegl1-mesa libegl1-mesa-dev libgbm-dev libgbm1 \
  libgl1-mesa-dev libgl1-mesa-dri libgl1-mesa-glx libglu1-mesa libglu1-mesa-dev \
  zlib1g-dev libudev-dev libinput-dev libxcb-xinerama0-dev libxcb-xinerama0 libts-dev
```

### Setup Important Symlinks (Important)
```
wget https://raw.githubusercontent.com/abhiTronix/raspberry-pi-cross-compilers/master/utils/SSymlinker
sudo chmod +x SSymlinker
./SSymlinker -s /usr/include/aarch64-linux-gnu/asm -d /usr/include
./SSymlinker -s /usr/include/aarch64-linux-gnu/gnu -d /usr/include
./SSymlinker -s /usr/include/aarch64-linux-gnu/bits -d /usr/include
./SSymlinker -s /usr/include/aarch64-linux-gnu/sys -d /usr/include
./SSymlinker -s /usr/include/aarch64-linux-gnu/openssl -d /usr/include
./SSymlinker -s /usr/lib/aarch64-linux-gnu/crtn.o -d /usr/lib/crtn.o
./SSymlinker -s /usr/lib/aarch64-linux-gnu/crt1.o -d /usr/lib/crt1.o
./SSymlinker -s /usr/lib/aarch64-linux-gnu/crti.o -d /usr/lib/crti.o

ln -s /usr/lib/aarch64-linux-gnu/*.so /usr/lib
```
Everything done, then reboot
```
reboot
```


## Steps/Settings for Host Ubuntu PC
Prepare for Qt and build environment:
```
# GCC
sudo apt install build-essential
# generic font configuration library - runtime
sudo apt install libfontconfig1

# OpenGL libraries
sudo apt install mesa-common-dev
sudo apt install libglu1-mesa-dev

# XCB xinerama extension
sudo apt install libxcb-xinerama0

# OpenGL EGL support
sudo apt install -y mesa-utils libegl1-mesa libegl1-mesa-dev libgbm-dev libgbm1 \
  libgl1-mesa-dev libgl1-mesa-dri libgl1-mesa-glx libglu1-mesa libglu1-mesa-dev \
  zlib1g-dev libudev-dev libinput-dev libxcb-xinerama0-dev libxcb-xinerama0 libts-dev
```

Toolchain for cross compile, download page:<br>
https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Bonus%20Raspberry%20Pi%20GCC%2064-Bit%20Toolchains/Raspberry%20Pi%20GCC%2064-Bit%20Cross-Compiler%20Toolchains/Bullseye/GCC%2010.2.0/

Install some library for debug:
```
sudo apt -y install git bison python-is-python3 gperf
sudo apt -y install libncurses5 libpython2.7
```
Some Ubuntu need to install libpython3.8 for cross compile debugger
```
sudo add-apt-repository ppa:deadsnakes/ppa
sudo apt install libpython3.8
```

Download Qt 5.15.17 source code from [Qt archive](https://download.qt.io/archive/qt/5.15/5.15.17/single/)
Then extract Qt source code in destination directory
```
cd ~
mkdir embedded
mkdir embedded/qt5.15.17OPiZ2W64EGLFS
# working directory
mkdir embedded/tools
# toolchain directory
tar xf ~/Downloads/cross-gcc-10.2.0-pi_64.tar.gz -C ~/embedded/tools/
# extract toolchange
tar xf ~/Downloads/qt-everywhere-opensource-src-5.15.17.tar.xz -C ~/embedded/qt5.15.17OPiZ2W64EGLFS/
# extract Qt 5 source
```
### Hack Qt source files
Create qmake for Orange Pi Allwinner H618 CPU<br>
Make qmake directory
```
cd ~/embedded/qt5.15.17OPiZ2W64EGLFS/
mkdir qt-everywhere-src-5.15.17/qtbase/mkspecs/devices/linux-sunxi-aarch64-eglfs-g++
```
Create qmake.conf file by nano
```
nano qt-everywhere-src-5.15.17/qtbase/mkspecs/devices/linux-sunxi-aarch64-eglfs-g++/qmake.conf
```
add following line:
```
include(../common/linux_device_pre.conf)

DISTRO_OPTS += deb-multi-arch
DISTRO_OPTS += aarch64

SYSROOT_INC = $$[QT_SYSROOT]/usr/include
SYSROOT_LIB = $$[QT_SYSROOT]/usr/lib

COMPILER_FLAGS += -march=armv8-a -mtune=cortex-a53

QMAKE_CFLAGS   += -I $${SYSROOT_INC} \
                  -I $${SYSROOT_INC}/$${GCC_MACHINE_DUMP}

QMAKE_CXXFLAGS += -I $${SYSROOT_INC} \
                  -I $${SYSROOT_INC}/$${GCC_MACHINE_DUMP}

QMAKE_CXXFLAGS_RELEASE += -O3

QMAKE_LFLAGS   += -Wl,-rpath-link,$$[QT_SYSROOT]/usr/lib \
                  -Wl,-rpath-link,$$[QT_SYSROOT]/lib

QMAKE_LIBS += -lrt -lpthread -ldl -lz

# Preferred eglfs backend
EGLFS_DEVICE_INTEGRATION = eglfs_kms

# Mali EGL and GLES2 are in fact located in the same .so file.
QMAKE_INCDIR_EGL        = $$[SYSROOT_INC]
QMAKE_LIBDIR_EGL        = $$[SYSROOT_LIB]
QMAKE_INCDIR_OPENGL_ES2 = $${QMAKE_INCDIR_EGL}
QMAKE_LIBDIR_OPENGL_ES2 = $${QMAKE_LIBDIR_EGL}

QMAKE_LIBS_EGL          = -lEGL
QMAKE_LIBS_OPENVG       = -lEGL -lOpenVG -lGLESv2
QMAKE_LIBS_OPENGL_ES2   = -lGLESv2

include(../common/linux_arm_device_post.conf)

load(qt_config)
```
ctrl-x save and exit<br>

Make qplatformdefs.h file
```
nano qt-everywhere-src-5.15.17/qtbase/mkspecs/devices/linux-sunxi-aarch64-eglfs-g++/qplatformdefs.h
```
add following line:
```
#include "../../linux-g++/qplatformdefs.h"
```
ctrl-x save and exit<br>

Copy linux-arm-gnueabi-g++ to linux-arm-gnueabihf-g++
```
cp -R qt-everywhere-src-5.15.17/qtbase/mkspecs/linux-arm-gnueabi-g++ qt-everywhere-src-5.15.17/qtbase/mkspecs/linux-arm-gnueabihf-g++
sed -i -e 's/arm-linux-gnueabi-/arm-linux-gnueabihf-/g' qt-everywhere-src-5.15.17/qtbase/mkspecs/linux-arm-gnueabihf-g++/qmake.conf
```

Create sysroot directory and sync files from Orange Pi for cross compile
```
mkdir sysroot sysroot/usr
rsync -avz root@192.168.1.83:/lib sysroot
rsync -avz root@192.168.1.83:/usr/include sysroot/usr
rsync -avz root@192.168.1.83:/usr/lib sysroot/usr
```
Repair symbolic link
```
wget https://raw.githubusercontent.com/riscv/riscv-poky/master/scripts/sysroot-relativelinks.py
chmod +x sysroot-relativelinks.py
./sysroot-relativelinks.py sysroot
```

Make qt5build for configuation and compile Qt
```
mkdir qt5build
cd qt5build

../qt-everywhere-src-5.15.17/configure -release -opengl es2 -device linux-sunxi-aarch64-eglfs-g++ \
  -device-option CROSS_COMPILE=~/embedded/tools/cross-pi-gcc-10.2.0-64/bin/aarch64-linux-gnu- \
  -sysroot ~/embedded/qt5.15.17OPiZ2W64EGLFS/sysroot -opensource -confirm-license \
  -skip qtwayland -skip qtlocation -skip qtscript -skip qtwebengine -make libs \
  -prefix /usr/local/qt5 -hostprefix ~/embedded/qt5.15.17OPiZ2W64EGLFS/qt5 \
  -no-use-gold-linker -v

make -j16
make install
```
Sync back Qt framework to Orange Pi
```
cd ..
rsync -avz sysroot/usr/local/qt5 root@192.168.1.83:/usr/local
```

### "Could not set cursor on screen HDMI1: -6" problem can be solved like this:
At Orange Pi, create file by 'nano /root/kms.conf' with content below
```
{
  "device": "/dev/dri/card0",
  "hwcursor": false,
  "pbuffers": true,
  "outputs": [
    {
      "name": "HDMI-A-1",
      "mode": "1920x1080"
    }
  ]
}
```

Add this line by 'nano /etc/rc.local' before 'exit'
```
export QT_QPA_EGLFS_KMS_CONFIG=/root/kms.conf
```

To solve cursor problem at cross compile debug, setup project environment<br>
At Qt Creator click 'Projects'<br>
At 'Run' Environment click 'Batch Edit'<br>
Insert following line:
```
export QT_QPA_EGLFS_KMS_CONFIG=/root/kms.conf
```
Click 'Ok'