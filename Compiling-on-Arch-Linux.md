### Acquire dependencies

Ensure system is current.
`# sudo pacman -Syu`

Install requisite packages.
`# sudo pacman -S base-devel cmake git wxgtk3 boost mesa-libgl`

### Acquire the code
```sh
$ cd ~/src # or wherever you keep your src folder
$ git clone git@github.com:hjnilsson/rme.git
```

### Compile standard binary
```sh
$ cd ~/src/rme
$ mkdir build && cd build
$ cmake ../ -D wxWidgets_CONFIG_EXECUTABLE:FILEPATH=/bin/wx-config-gtk3 ;
$ make -j $(nproc)
```

### Compile release build
```sh
$ cd ~/src/rme
$ mkdir build_release
$ cd build_release
$ cmake ../ \
   -D CMAKE_BUILD_TYPE:STRING=RELEASE \
   -D CMAKE_CXX_FLAGS:STRING="-march=native" \
   -D OpenGL_GL_PREFERENCE:STRING=GLVND \
   -D wxWidgets_CONFIG_EXECUTABLE:FILEPATH=/bin/wx-config-gtk3 ;
$ make -j $(nproc)
```

### Compile debug build
```sh
$ cd ~/src/rme
$ mkdir build_release
$ cd build_release
$ cmake ../ \
   -D CMAKE_BUILD_TYPE:STRING=DEBUG \
   -D CMAKE_CXX_FLAGS:STRING="-mtune=native" \
   -D OpenGL_GL_PREFERENCE:STRING=GLVND \
   -D wxWidgets_CONFIG_EXECUTABLE:FILEPATH=/bin/wx-config-gtk3 ;
$ make -j $(nproc)
```

### Running Remere's Map Editor
After your chosen build is complete the rme binary will be in the build directory with execute bit already set. You may launch it from here.

### Updating build
```sh
$ cd ~/src/rme
$ rm -fv $(pwd)/build*/*
$ git pull
```
From here, `cd` into your chosen build directory and run the corresponding `cmake` and `make` commands again.