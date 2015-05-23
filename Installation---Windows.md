The following instructions target the 32-bit platform; compiling the 64-bit version should be as easy as downloading the x64 files instead.

## Dependencies

Building the node-canvas module requires:

1. A global installation of [node-gyp](https://github.com/TooTallNate/node-gyp), which requires:
  - Python 2.7 for Windows
  - Microsoft Visual C++ 2010 (or 2012/13)
2. GTK 2
3. For optional JPEG support (pending [#458](https://github.com/Automattic/node-canvas/pull/458)): libjpeg-turbo

## 1. Installing node-gyp

- Download and run the latest [2.7.x Python installer](http://www.python.org/getit/) (`v3.x.x` is _**not**_ supported).
- Add Python directory (e.g `C:\Program Files\Python`) to the `PATH` environment variable.
- Download and install the free [Visual Studio C++ 2010 Express](http://www.microsoft.com/visualstudio/en-us/products/2010-editions/visual-cpp-express). Newer editions *should* work too.
- Install node-gyp globally with `npm install -g node-gyp`.

*Notes:*

- You can force gyp to use a specific edition of VS, by providing a `--msvs_version=2013` hint to `npm install canvas` (if you're installing from scratch) or `node-gyp rebuild` (if you're building node-canvas).
- If anything goes wrong, please refer to the [node-gyp documentation](https://github.com/TooTallNate/node-gyp#installation).

## 2. Installing GTK 2

You will need the [cairo](http://cairographics.org) library which is bundled in GTK. Download the GTK 2 bundle for [Win32](http://www.gtk.org/download/win32.php) or [Win64](http://www.gtk.org/download/win64.php) (these instructions used [that zip](http://ftp.gnome.org/pub/gnome/binaries/win32/gtk+/2.24/gtk+-bundle_2.24.10-20120208_win32.zip)). Unzip the contents in `C:\GTK`.

*Notes:*

- Both GTK and Node.js need either be 64bit or 32bit to compile successfully.
- Download GTK 2, _**not GTK 3**_, which is missing the required libpng. If you get linker errors you've most likely picked the wrong bundle.
- If you use a different location than `C:\GTK`, modify the `binding.gyp` file to reflect this.

## 3. Installing libjpeg-turbo

Download the latest [libjpeg-turbo SDK for Visual C++](http://sourceforge.net/projects/libjpeg-turbo/) (currently `libjpeg-turbo-1.4.0-vc.exe`) and install to its default location (`C:\libjpeg-turbo`).

## Build instructions

In the root of the node-canvas module you may use node-gyp to build the native module:

    node-gyp rebuild