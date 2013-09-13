Installing node-canvas on Ubuntu (and other Debian-based distributions) is easy!

## Installing node.js 0.4.2

    $ git clone https://github.com/joyent/node.git
    $ cd node
    $ git checkout v0.4.2
    $ ./configure
    $ make
    $ sudo make install
    $ cd ..

## Installing npm

    $ git clone https://github.com/isaacs/npm
    $ cd npm
    $ git checkout v1.0.1
    $ git submodule update --init --recursive
    $ sudo make install
    $ cd ..

## Installing dependencies

    $ sudo apt-get update 
    $ sudo apt-get install libcairo2-dev libjpeg8-dev libpango1.0-dev libgif-dev build-essential g++

Important: ``libjpeg8-dev`` is required rather than just ``libjpeg-dev``

## Installing node-canvas

    $ sudo npm install canvas

or from source:

    $ node-waf configure build