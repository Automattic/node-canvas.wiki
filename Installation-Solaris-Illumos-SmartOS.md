You need to install the following packages on Solaris/Illumos/SmartOS (e.g. Joyent) before `npm install canvas` will run cleanly:

    pkgin install cairo
    pkgin install pkg-config
    pkgin install xproto
    pkgin install renderproto
    pkgin install kbproto
    pkgin install xextproto

