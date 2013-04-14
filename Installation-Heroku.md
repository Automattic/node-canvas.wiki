For the general set-up of a node.js app on Heroku's platform, see [Heroku's Devcenter article on getting started](https://devcenter.heroku.com/articles/nodejs).

Unfortunately, `node-canvas` doesn't work out of the box on Heroku because it needs the Cairo graphics library to be present in order to build. Cairo isn't installed on Heroku dynos by default.

You have two main options for deploying a node app that uses node-canvas to Heroku:

 * Use a custom buildpack for Heroku that installs Cairo for you
 * Use a fork of node-canvas that bundles pre-compiled libraries

With some fussing it is also possible to add Cairo binaries to your app's repository directly, but that isn't recommended.

## Using a custom build pack

@mojodna has updated @bloomtime's [cairo branch](https://github.com/mojodna/heroku-buildpack-nodejs/tree/cairo) of their custom buildpack for Node.js on Heroku.  It installs a pre-compiled copy of Cairo (and dependencies) before running `npm install`. The Cairo build was (kind of) produced with Heroku's Vulcan build tool following [this tutorial](http://ryandaigle.com/a/using-vulcan-to-build-binary-dependencies-on-heroku) and added to the buildpack as [described in the Heroku Devcenter](https://devcenter.heroku.com/articles/buildpack-binaries).

To use it, run `heroku config:add BUILDPACK_URL=git://github.com/mojodna/heroku-buildpack-nodejs.git#cairo` and then simply add `node-canvas` to your `package.json` and deploy as normal:

```json
  "dependencies": {
    "canvas": "*"
  }
```

At the time of writing this buildpack is identical to the official Heroku node.js one with the addition of Cairo support. Keep an eye on changes if you rely on this buildpack, or create your own fork and watch the official/supported buildpack to make sure you're up to date.

## Using a fork of node-canvas

Github user @elspoono has [a fork of node-canvas that has been adapted for Heroku](https://github.com/elspoono/node-canvas-heroku).

It is slightly out of date at the time of writing but it works well enough. You need to reference this from your `package.json` file using the git URL because it's not published to npm. If you're developing locally you'll want to install the official version of canvas first. You can have the best of both worlds by putting the equivalent version of the original canvas lib in your `devDependencies`, which Heroku won't install:

```json
  "dependencies": {
    "canvas": "git://github.com/elspoono/node-canvas-heroku.git"
  },
  "devDependencies": {
    "canvas": "~0.8.1"
  }
```

## Possible issues

If something doesn't work, file an issue with the respective projects [bloomtime/heroku-buildpack-nodejs](https://github.com/bloomtime/heroku-buildpack-nodejs) or [node-canvas-heroku](https://github.com/elspoono/node-canvas-heroku/issues)).