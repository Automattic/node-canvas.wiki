## Dependencies

Building the node-canvas module requires:

1. A global installation of node-gyp.
2. GTK 2
3. For optional JPEG support (node-canvas 2.0 and later): libjpeg-turbo

## Install Manually

### 1. Installing node-gyp

Follow the instructions here: https://github.com/nodejs/node-gyp#on-windows

### 2. Installing GTK 2

You will need the [cairo](https://cairographics.org) library which is bundled in GTK. Download the GTK 2 bundle for [Win32](https://ftp.gnome.org/pub/GNOME/binaries/win32/gtk+/2.24/gtk+-bundle_2.24.10-20120208_win32.zip) or [Win64](https://ftp.gnome.org/pub/GNOME/binaries/win64/gtk+/2.22/gtk+-bundle_2.22.1-20101229_win64.zip). Unzip the contents in `C:\GTK`.

*Notes:*

- Both GTK and Node.js need either be 64bit or 32bit to compile successfully.
- Download GTK 2, _**not GTK 3**_, which is missing the required libpng. If you get linker errors you've most likely picked the wrong bundle.
- If you use a different location than `C:\GTK`, add a `GTK_Root` argument to `npm install` or `node-gyp rebuild`. For example: `node-gyp rebuild --GTK_Root=C:\somewhere\GTK`.

### 3. Installing libjpeg-turbo (optional, for JPEG support; node-canvas 2.0 and later)

Download the latest [libjpeg-turbo SDK for Visual C++](https://sourceforge.net/projects/libjpeg-turbo/files/) (currently `libjpeg-turbo-2.0.0-vc.exe` or `libjpeg-turbo-2.0.0-vc64.exe`) and install to its default location (`C:\libjpeg-turbo` if 32bit or `C:\libjpeg-turbo64` if 64bit).

*Notes:*

- Both libjpeg-turbo and Node.js need either be 64bit or 32bit to compile successfully.
- If you use a different location, add a `jpeg_root` argument to `npm install` or `node-gyp rebuild`. For example: `node-gyp rebuild --jpeg_root=C:\somewhere\libjpeg-turbo`.

### 4. Installing node-canvas

After all dependencies are setup, `npm install canvas` or `yarn add canvas`.


## Install with Chocolatey

⚠️ **Be aware that according to [known](https://github.com/Automattic/node-canvas/issues/843) Chocolatey issues it is better to use instructions for [manual install](#install-manually), provided above. If you figure out a way to fix the chocolatey instructions, feel free to edit this wiki.**

All the dependencies can be installed with [Chocolatey](https://chocolatey.org), the package manager for Windows.

1. `choco install -y python2 gtk-runtime microsoft-build-tools libjpeg-turbo` (may require sudo/Administrator and [reboot](https://chocolatey.org/packages/microsoft-build-tools)).
2. You will need the [cairo](https://cairographics.org) library which is bundled in GTK. Download the GTK 2 bundle for [Win32](https://ftp.gnome.org/pub/GNOME/binaries/win32/gtk+/2.24/gtk+-bundle_2.24.10-20120208_win32.zip) or [Win64](https://ftp.gnome.org/pub/GNOME/binaries/win64/gtk+/2.22/gtk+-bundle_2.22.1-20101229_win64.zip). Unzip the contents in `C:\GTK`.
3. Run `npm install canvas` or `yarn add canvas` with command line from your project folder.