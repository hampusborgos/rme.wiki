### Acquire dependencies
Ensure your system is current & install required packages:
```sh 
$ sudo pacman -Syu
$ sudo pacman -S asio base-devel cmake fmt freeglut git mesa nlohmann-json wxwidgets-gtk3 
```
### Clone the project
```sh
$ git clone git@github.com:hjnilsson/rme.git
```
### Building & compiling the project
```sh
$ mkdir rme/build && cd rme/build && cmake .. && make -j $(nproc)
```
If using CMake > 3.11, you might get a [warning](https://cmake.org/cmake/help/latest/policy/CMP0072.html) regarding FindOpenGL during the CMake step. To resolve this, specify the `OpenGL_GL_PREFERENCE` option when calling CMake:
```sh
$ cmake .. -D OpenGL_GL_PREFERENCE:STRING=GLVND ...
```
### Running Remere's Map Editor
```sh
$ ./rme
```