The following instructions target the 32-bit platform; compiling the 64-bit version should be as easy as downloading the x64 files instead.

## Dependencies

Building the node-canvas module requires:

1. A global installation of [node-gyp](https://github.com/TooTallNate/node-gyp), which requires:
  - Python 2.7 for Windows
  - Microsoft Visual C++ 2010 (“Express” is free) 
2. GTK 2
3. For optional JPEG support (pending [#458](https://github.com/Automattic/node-canvas/pull/458)): libjpeg-turbo

## 1. Installing node-gyp

### Python for Windows

Download and run the latest [2.7.x installer](http://www.python.org/getit/) (currently "Python 2.7.3 Windows Installer"). Add Python directory (e.g `C:\Program Files\Python`) to the `PATH` environment variable.

### Microsoft Visual C++ 2010 Express

We will need the MSBuild system (which is built in VC++ 2010 Express). Download [VC++2010 Express](http://www.microsoft.com/visualstudio/en-us/products/2010-editions/visual-cpp-express) and install it. 

### node-gyp

Install node-gyp with `npm`:

    npm install -g node-gyp

If anything goes wrong, please refer to the [node-gyp documentation](https://github.com/TooTallNate/node-gyp#installation).

## 2. Installing GTK 2

You will need the [cairo](http://cairographics.org) library which is bundled in GTK. Download the GTK 2 bundle for [Win32](http://www.gtk.org/download/win32.php) or [Win64](http://www.gtk.org/download/win64.php) (these instructions used [that zip](http://ftp.gnome.org/pub/gnome/binaries/win32/gtk+/2.24/gtk+-bundle_2.24.10-20120208_win32.zip)). Unzip the contents in `C:\GTK`.

*Notes:*

- Both GTK and Node.js need either be 64bit or 32bit to compile successfully.
- Download GTK 2, **not GTK 3**, which is missing the required libpng. If you get linker errors you've most likely picked the wrong bundle.
- If you use a different location than `C:\GTK`, modify the `binding.gyp` file to reflect this.

## 3. Installing libjpeg-turbo

Download the latest [libjpeg-turbo SDK for Visual C++](http://sourceforge.net/projects/libjpeg-turbo/) (currently `libjpeg-turbo-1.4.0-vc.exe`) and install to its default location (`C:\libjpeg-turbo`).

## Build instructions

In the root of the node-canvas module you may use node-gyp to build the native module:

    node-gyp configure build