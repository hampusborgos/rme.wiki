Install the package manager Homebrew: http://brew.sh

Install dependencies
```bash
brew install git cmake wxmac boost libarchive vcpkg
```

Install vcpkg (required by rme's dependencies)
```bash
git clone https://github.com/microsoft/vcpkg
cd vcpkg
./bootstrap-vcpkg.sh
cd ..
```

Install C++ dependencies
```bash
vcpkg install asio
vcpkg install nlohmann-json
vcpkg install wxWidgets
```

Install dependencies

Clone the project
```bash
git clone https://github.com/hjnilsson/rme.git
```

Prepare build directory and build
```bash
cd rme
mkdir build
cd build
cmake -DCMAKE_TOOLCHAIN_FILE=../../vcpkg/scripts/buildsystems/vcpkg.cmake ..
make -j4
```
Run the editor
```bash
./rme
```
