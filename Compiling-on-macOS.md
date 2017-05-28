Install the package manager Homebrew: http://brew.sh

Install dependencies
```bash
brew install git cmake wxmac boost libarchive
```

Clone the project
```bash
git clone https://github.com/hjnilsson/rme.git
```

Prepare build directory and build
```bash
mkdir rme/build && cd rme/build && cmake .. && make -j4
```
Run the editor
```bash
./rme
```
