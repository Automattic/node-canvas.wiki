Installing node-canvas on Fedora 18 (and other rpm-based distributions):

## Installing dependencies

    $ su -c 'yum install cairo cairo-devel cairomm-devel libjpeg-turbo-devel pango pango-devel pangomm pangomm-devel giflib-devel'

in centos some font will not be installed by default, so need install it yourself

```shell
yum search arial
yum install liberation-sans-fonts.noarch
```

## Installing node-canvas

    $ npm install canvas

