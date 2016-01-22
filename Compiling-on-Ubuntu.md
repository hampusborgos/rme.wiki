Update system with
`sudo apt-get update`

Install dependencies
```
# sudo apt-get install build-essential git cmake libwxgtk3.0-dev libwxgtk3.0-0-dbg libboost-all-dev libgl1-mesa-dev libarchive-dev
```

Everything else is the same
```bash
$ git clone git@github.com:hjnilsson/rme.git
$ cd rme
$ mkdir build && cd build
$ cmake ..
$ make -j `nproc`
$ ./rme
```