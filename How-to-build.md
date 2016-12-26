Recommended tools:
* powershell
* choco

(using choco install):

* cmake (add manually to $PATH later)
* make

(external, just add to path)

* arm-none-eabi-gdb
* MinGW-w64


To build:

* cd SolderingStation
* mkdir build
* cd build
* cmake -G "Eclipse CDT4 - MinGW Makefiles" ..\Firmware\
* make -j4 (or different numer depends on cores available)


Created Eclipse project can be than imported in eclipse, build and run.