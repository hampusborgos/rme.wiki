### Install Visual Studio (VS 2019 community or later)
https://visualstudio.microsoft.com/vs/

### Install Git Bash
https://gitforwindows.org/

### Install vcpkg
* Run Git Bash
* Go to root directory `cd /c`
* Clone vspkg `git clone https://github.com/Microsoft/vcpkg`
* Enter the folder `cd vcpkg`
* Run bootstrap `./bootstrap-vcpkg.bat`

### Install dependencies
* Run `./vcpkg install wxwidgets:x64-windows boost:x64-windows libarchive:x64-windows`
* Make libraris available to Visual Studio `./vcpkg integrate install`

### Clone project
* Create and enter the directory where you want the sources `mkdir /c/developer && cd /c/developer`
* Clone RME `git clone https://github.com/hjnilsson/rme.git`

### Build and run
* Open `C:\developer\rme\vcproj\RME.sln` in Visual Studio
* In the menu bar - go to Project -> RME properties... -> Debugging -> Set 'Environment to: `PATH=%PATH%;$(SolutionDir)..\dependencies\vs\bin`
* Choose Debug/Release and x64
* Press F5 to start debugging