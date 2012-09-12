The following instructions target the 32bit platform since by the time this is written, node x64 is unstable. compiling the x64 version should be as easy as downloading the x64 files instead.

## Installing Python for Windows

Python is necessary for building the cairo lib. Go to http://www.python.org/getit/ and download the last version, "Python 2.7.3 Windows Installer" (Windows binary -- does not include source), install it.

## Installing cairo library

You will need cairo library which is bundled in GTK [1]. Go to http://www.gtk.org/download/win32.php and download the all-in-one bundle (these instructions used the following zip http://ftp.gnome.org/pub/gnome/binaries/win32/gtk+/2.24/gtk+-bundle_2.24.10-20120208_win32.zip). Unzip the contents in C:\GTK (if you want to change this you must modify the binding.gyp file to reflect your changes),
and add "C:\GTK\bin;" to the PATH environment variale in Windows, it's necessary for node-canvas runtime to load those libs.

[1] http://cairographics.org/download/

## Installing node-gyp

In order to install node-gyp you will need node package manager (npm). To check if you have it installed simply type npm in a console and let the os find it for you. If you don't have it, then start a new command prompt in the NODE_LOCATION\deps\npm folder and install it by posting the following command:

    node cli.js install npm -gf

After that, update npm to the latest version, required for node-gyp by posting the command:

    npm update -g npm

When you have npm up and running you may install the node-gyp build system by giving the command:

    npm install -g node-gyp

You should now be able to type node-gyp in your command prompt and have node-gyp's help screen displayed.

## Build instructions

In the root of the node-canvas module you may use node-gyp to build the native module:

    node-gyp configure build