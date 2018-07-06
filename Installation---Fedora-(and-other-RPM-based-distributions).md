Installing node-canvas on Fedora 18 (and other RPM-based distributions):

## Installing dependencies

    $ sudo yum install cairo-devel libjpeg-turbo-devel pango-devel giflib-devel

in centos some font will not be installed by default, so need install it yourself

```shell
yum search arial
yum install liberation-sans-fonts.noarch
```

## Installing node-canvas

    $ npm install canvas