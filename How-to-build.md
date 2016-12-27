Recommended tools:
* powershell
  * should be present in Windows 7 and above
* choco
  * run powershell as admin
  * Set-ExecutionPolicy -ExecutionPolicy RemoteSigned
  * [https://chocolatey.org/install](https://chocolatey.org/install)

(using choco install):

* cmake (add manually to $PATH later)
  * choco install cmake (still in powershell running as admin)
* make
  * choco install make
* git
  * choco install git

(external, just add to path)

* arm-none-eabi-g++ 5.4+ [https://launchpad.net/gcc-arm-embedded/+download](https://launchpad.net/gcc-arm-embedded/+download)
* MinGW-w64 [https://sourceforge.net/projects/mingw-w64/](https://sourceforge.net/projects/mingw-w64/)
* clang [http://releases.llvm.org/download.html](http://releases.llvm.org/download.html)

To build:

* cd SolderingStation\Firmware\scripts
* compile_arm.ps1

Unit tests:

* cd SolderingStation\Firmware\scripts
* unit_tests.ps1

Clang-format:

* cd SolderingStation\Firmware\scripts
* format.ps1

If getting any errors:
* check PATH
* check version of tools
* close and reopen powershell
* rm build 
* Repeat "To build" steps


Created Eclipse project can be than imported in eclipse (Import ./SolderingStation/build), build and run.