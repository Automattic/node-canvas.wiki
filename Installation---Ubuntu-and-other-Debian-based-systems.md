Installing node-canvas on Ubuntu (and other Debian-based distributions, even raspbian) is easy!

## Installing dependencies

    $ sudo apt-get update 
    $ sudo apt-get install libcairo2-dev libjpeg-dev libpango1.0-dev libgif-dev librsvg2-dev build-essential g++

Note that libgif-def, librsvg2-dev and libjpeg-dev are optional, and only required if you want gif, svg and jpeg support, respectively.

## Installing node-canvas

    $ npm install canvas