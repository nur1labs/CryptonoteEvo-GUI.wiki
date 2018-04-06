CryptonoteEvo-GUI
cryptonote evo gui

LInux
1. Requirement Qt5
Ubuntu Command input:
sudo apt install qt5-qmake qtbase5-dev qtbase5-dev-tools

For Call and installing

Windows
None

MacOS
None

Linux
$ git clone https://github.com/FndNur1Labs/CryptonoteEvo.git
$ cd CryptonoteEvo
$ mkdir -p build
$ cd build
$ cmake ..
$ make -j4 CryptonoteEvo-crypto
$ cd ../..
$ git clone https://github.com/Nur1Labs/CryptonoteEvo-GUI.git
$ cd CryptonoteEvo-GUI
$ mkdir -p build
$ cd build
$ cmake ..
$ make -j4