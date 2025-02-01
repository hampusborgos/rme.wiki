Update package index files
```bash
sudo apt-get update
```

Install dependencies (Ubuntu < 20.04)
```bash
sudo apt-get install git cmake libasio-dev nlohmann-json3-dev libfmt-dev libglu1-mesa-dev libwxgtk3.0-dev libarchive-dev freeglut3-dev libxmu-dev libxi-dev
```

Install dependencies (Ubuntu 20.04)
```bash
sudo apt-get install git cmake libasio-dev nlohmann-json3-dev libfmt-dev libglu1-mesa-dev libwxgtk3.0-gtk3-dev libarchive-dev freeglut3-dev libxmu-dev libxi-dev
```

Install dependencies (Ubuntu 22.04)
```bash
sudo apt-get install git cmake libasio-dev nlohmann-json3-dev libfmt-dev libglu1-mesa-dev libwxgtk3.2-dev libarchive-dev freeglut3-dev libxmu-dev libxi-dev libboost-thread-dev
```


Clone the project
```bash
git clone https://github.com/hampusborgos/rme.git
```

Prepare build directory and build
```bash
mkdir rme/build && cd rme/build && cmake .. && make -j `nproc`
```
Run the editor
```bash
./rme
```
