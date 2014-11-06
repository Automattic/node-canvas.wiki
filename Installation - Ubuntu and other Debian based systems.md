Installing node-canvas on Ubuntu (and other Debian-based distributions, even raspbian) is easy!

## Installing dependencies

    $ sudo apt-get update 
    $ sudo apt-get install libcairo2-dev libjpeg8-dev libpango1.0-dev libgif-dev build-essential g++

Important: ``libjpeg8-dev`` is required rather than just ``libjpeg-dev``

## Installing node-canvas

    $ sudo npm install canvas

or from source:

    $ npm install canvas