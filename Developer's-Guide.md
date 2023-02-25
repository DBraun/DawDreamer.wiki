## Getting started

Clone this repo and update submodules: `git submodule update --init --recursive`

## Linux

If you don't already have python3 installed, do

`apt-get install -yq --no-install-recommends python3 python3.10-dev`
Then set these environment variables, confirming that they make sense for your system.
```bash
export PYTHONLIBPATH=/usr/lib/python3.10
export PYTHONINCLUDEPATH=/usr/include/python3.10
```

Then look at the content of the script `build_linux.sh`. If you're on Ubuntu instead of CentOS, then instead of the `yum install` command, you'd substitute the following:
```
apt-get install -yq --no-install-recommends \
ca-certificates \
build-essential \
clang \
pkg-config \
libboost-all-dev \
libboost-python-dev \
libfreetype6-dev \
libx11-dev \
libxinerama-dev \
libxrandr-dev \
libxcursor-dev \
mesa-common-dev \
libasound2-dev \
freeglut3-dev \
libxcomposite-dev \
libcurl4-gnutls-dev \
git \
cmake \
python3 \
python3.10-dev
```
After confirming `build_linux.sh` makes sense for your operating system, run `sh build_linux.sh`. When it finishes, you can proceed to the section "Building a Wheel".

## Docker

To build an image with the `Dockerfile`, run:

```bash
docker build -t dawdreamer .
```
Then run the dockerfile:
```bash
docker run -it dawdreamer /bin/bash
```

See https://github.com/DBraun/DawDreamer/issues/82#issuecomment-1097937567

## Windows and macOS

### Pre-requisite software:

* [CMake](https://cmake.org/download/)
* Python
  * On Windows install [Python 3.9.x Windows x86-64](https://www.python.org/downloads/release/python-3912/) to `C:/Python39`
  * On macOS install with the standard settings (including the Pylauncher) [Python 3.9.12 (macOS) Universal Installer](https://www.python.org/downloads/release/python-3912/)

### Environment Variables:
These are case-sensitive and feel free to replace `3.9` for your needs.
* `PYTHONMAJOR`: 3.9
* `pythonLocation`:
  * `C:\Python39` on Windows
  * `/Library/Frameworks/Python.framework/Versions/3.9` on macOS
  * `/usr/local/opt/python@3.9/Frameworks/Python.framework/Versions/3.9` on macOS, if you installed Python with homebrew

### Install Faust Libraries

The [Faust Libraries](https://github.com/grame-cncm/faustlibraries) should already be in the `dawdreamer/faustlibraries` directory of this repo. If you *aren't* going to create a wheel, you need to copy the Faust Libraries to a specific location:

* macOS / Linux: Download [Faust Libraries](https://github.com/grame-cncm/faustlibraries) to `/usr/local/share/faust` or `/usr/share/faust`. Example file path: `/usr/local/share/faust/stdfaust.lib`
* Windows:  Download [Faust Libraries](https://github.com/grame-cncm/faustlibraries) to `C:/share/faust`. The reason is that we're using `C:/Python39/python.exe`, so the sibling directory would be `C:/share/faust`. Example file path: `C:/Python39/share/faust/stdfaust.lib`

### Install Libfaust (optional)

Faust depends on precompiled libraries which are already in `thirdparty/libfaust`. Although not necessary, if you'd like to compile these yourself, please follow the instructions for [TD-Faust](https://github.com/DBraun/TD-Faust/) (Downloading TouchDesigner is not necessary).

### Build libsamplerate

```bash
cd thirdparty/libsamplerate
cmake -DCMAKE_BUILD_TYPE=Release -Bbuild_release
cmake --build build_release --config Release
```

### Building DawDreamer

You can find a working Linux Makefile, Visual Studio Solution, and Xcode Project in the `Builds/` folder. If you want to make changes, the best way is to get [JUCE's Projucer](https://juce.com/get-juce) and open `DawDreamer.jucer`.

#### Windows

In an x64 Native Tools Command Prompt for Visual Studio, run `msbuild Builds/VisualStudio2019/DawDreamer.sln /property:Configuration=Release`. This will automatically use a post-build command which moves the recently built `dawdreamer.dll` to `C:/Python39`. This command should also move `thirdparty/libfaust/win-x64/Release/bin/faust.dll` to this directory.

In order to build in Debug, you must unzip `thirdparty/libfaust/win-x64/Debug/bin/faust.zip` into `faust.dll` in the same folder. You'd also have to compile libsamplerate similarly, replacing `debug` in the instructions with `release`.

#### MacOS

On macOS, you can run `build_macos.sh` with a few modifications if you read its comments. Note that it will move the `dawdreamer.so` and `libfaust.2.dylib` to the `tests` folder so that you can run the tests there without building and installing a wheel.

## Building a Wheel

Inside the root of this DawDreamer repo, [build a wheel](https://packaging.python.org/guides/distributing-packages-using-setuptools/#platform-wheels):

Install the `build` and `wheel` modules:

`pip install build wheel`

Build the wheel:

`python -m build --wheel`

Then install the wheel:

`pip install dist/dawdreamer.whl` with the correct file path to the wheel.

## Tests

Go to the [`tests`](https://github.com/DBraun/DawDreamer/tree/main/tests) directory and follow the instructions.