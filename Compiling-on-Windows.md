### Install Visual Studio (VS 2019 community or later)
https://visualstudio.microsoft.com/vs/

### Install Git Bash
https://gitforwindows.org/

### Install vcpkg
* Start Git Bash
* Go to root directory `cd /c`
* Clone vspkg `git clone https://github.com/Microsoft/vcpkg`
* Enter the directory `cd vcpkg`
* Run bootstrap `./bootstrap-vcpkg.bat`

### Install dependencies
* Choose 32 or 64 bit or both. This will take some time so be patient.
  * 32 bit: `./vcpkg install wxwidgets boost libarchive`
  * 64 bit: `./vcpkg install wxwidgets:x64-windows boost:x64-windows libarchive:x64-windows`
* Make libraris available to Visual Studio `./vcpkg integrate install`

### Clone project
* Create and enter the directory where you want the sources `mkdir /c/developer && cd /c/developer`
* Clone RME `git clone https://github.com/hjnilsson/rme.git`

### Build and run
* Open `C:\developer\rme\vcproj\RME.sln` in Visual Studio
* Choose Debug/Release and Win32/x64 in the tool bar
* In the menu bar - Go to _Project_ -> _RME properties..._ -> _Debugging_ -> Set _Environment_ to: `PATH=%PATH%;$(SolutionDir)..\dependencies\vs\bin`
* Press _OK_ to save the properties
* Press F5 to start debugging