<span style="color:#FF0000">This guide is outdated!</span>

Update system with
`# pacman -Syu`

Install dependencies
`# pacman -S git wxgtk boost mesa-libgl libarchive`

Everything else is the same
```bash
$ git clone git@github.com:hjnilsson/rme.git
$ cd rme
$ mkdir build && cd build
$ cmake ..
$ make -j `nproc`
$ ./rme
```
