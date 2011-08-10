Installing node-canvas on Ubuntu (and other Debian-based distributions) is easy!

## Installing Cairo

    $ sudo apt-get install libcairo2-dev libjpeg8-dev

Important: ``libjpeg8-dev`` is required rather than just ``libjpeg-dev``

## Installing node-canvas

    $ npm install canvas

or from source:

    $ node-waf configure build
