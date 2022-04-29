## Linux

To build `DawDreamer` on Linux, refer to the steps inside the `Dockerfile` and or the GitHub actions.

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

## Pre-requisite software:

* [CMake](https://cmake.org/download/)
* Python
  * On Windows install [Python 3.9.x Windows x86-64](https://www.python.org/downloads/release/python-3912/) to `C:/Python39`
  * On macOS install with the standard settings (including the Pylauncher) [Python 3.9.12 (macOS) Universal Installer](https://www.python.org/downloads/release/python-3912/)

## Environment Variables:
These are case-sensitive and feel free to replace `3.9` for your needs.
* `PYTHONMAJOR`: 3.9
* `pythonLocation`:
  * `C:\Python39` on Windows
  * `/Library/Frameworks/Python.framework/Versions/3.9` on macOS
  * `/usr/local/opt/python@3.9/Frameworks/Python.framework/Versions/3.9` on macOS, if you installed Python with homebrew

## Install Faust Libraries

In order to make a Python wheel later, you need to clone [Faust Libraries](https://github.com/grame-cncm/faustlibraries) to the `dawdreamer/faustlibraries` directory of the repo. If you don't want to make and install a wheel (for instance you only want to create `dawdreamer.so` or `dawdreamer.pyd`), then you don't need to clone Faust Libraries. Instead it's sufficient to follow the steps below for each platform. (If you are making wheels you do not need to do these steps.)

* macOS / Linux: Download [Faust Libraries](https://github.com/grame-cncm/faustlibraries) to `/usr/local/share/faust` or `/usr/share/faust`. Example file path: `/usr/local/share/faust/stdfaust.lib`
* Windows:  Download [Faust Libraries](https://github.com/grame-cncm/faustlibraries) to `C:/share/faust`. The reason is that we're using `C:/Python39/python.exe`, so the sibling directory would be `C:/share/faust`. Example file path: `C:/Python39/share/faust/stdfaust.lib`

## Install Libfaust

Faust depends on precompiled libraries in `thirdparty/libfaust`. If you'd like to compile these yourself, please follow the instructions for [TD-FAUST](https://github.com/DBraun/TD-Faust/) (Downloading TouchDesigner is not necessary).

## Build libsamplerate

### Windows

```bash
cd thirdparty/libsamplerate
mkdir build_release
cmake -DCMAKE_BUILD_TYPE=Release -Bbuild_release
cd build_release
msbuild libsamplerate.sln /property:Configuration=Release
```

### macOS

```bash
cd thirdparty/libsamplerate
mkdir build_release
cmake -DCMAKE_BUILD_TYPE=Release -Bbuild_release
make --directory=build_release
```

## Building DawDreamer

You can find a working Linux Makefile, Visual Studio Solution, and Xcode Project in the `Builds/` folder. If you want to make changes, the best way is to get [JUCE's Projucer](https://juce.com/get-juce) and open `DawDreamer.jucer`.

### Windows

Open `Builds/VisualStudio2019/DawDreamer.sln` and build in Release mode. Note the post-build command, which moves the recently built `dawdreamer.dll` to `C:/Python39`. This command should also move `thirdparty/libfaust/win-x64/Release/bin/faust.dll` to this directory.

In order to build in Debug, you must unzip `thirdparty/libfaust/win-x64/Debug/bin/faust.zip` into `faust.dll` in the same folder. You'd also have to compile libsamplerate similarly, replacing `debug` in the instructions with `release`.

### MacOS

On macOS, you can run `build_macos.sh` with a few modifications if you read its comments. Note that it will move the `dawdreamer.so` and `libfaust.2.dylib` to the `tests` folder so that you can run the tests there without building and installing a wheel.

## Building a Wheel (optional)

Inside the root of this DawDreamer repo, [build a wheel](https://packaging.python.org/guides/distributing-packages-using-setuptools/#platform-wheels):

`py -m build --wheel` on Windows, or on macOS: `python -m build --wheel`.

Then install the wheel:

`pip install dist/dawdreamer.whl` with the correct file path to the wheel.

## Tests (not optional 😉)

Go to the `tests` directory and follow the instructions.