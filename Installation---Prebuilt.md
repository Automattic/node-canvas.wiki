There's an *unofficial* [prebuilt NPM module](https://github.com/chearon/node-canvas-prebuilt) that uses node-pre-gyp to download preassembled binaries so you avoid any node-gyp errors. Right now 64 bit Windows, OSX and Linux are supported.

It comes bundled with Pango, Cairo, etc.

## Install

Just run

```
npm install canvas-prebuilt
```

And instead of doing `require('canvas')` you'll need to do `require('canvas-prebuilt')`. You may also need to replace `canvas` with `canvas-prebuilt` in your `package.json` dependencies.

## Disclaimer

Please note that `canvas-prebuilt` is a **totally separate project** and I'm just leaving this here in hopes of helping people who are having compilation problems.