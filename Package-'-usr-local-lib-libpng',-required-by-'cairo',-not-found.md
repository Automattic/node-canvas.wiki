[root@host03 cairo-1.10.2]# npm install canvas

> canvas@1.6.13 install /home/bss/igs/node_modules/canvas
> node-gyp rebuild

Package /usr/local/lib/libpng was not found in the pkg-config search path.
Perhaps you should add the directory containing `/usr/local/lib/libpng.pc'
to the PKG_CONFIG_PATH environment variable
Package '/usr/local/lib/libpng', required by 'cairo', not found
gyp: Call to './util/has_lib.sh freetype' returned exit status 0 while in binding.gyp. while trying to load binding.gyp
gyp ERR! configure error 
gyp ERR! stack Error: `gyp` failed with exit code: 1
gyp ERR! stack     at ChildProcess.onCpExit (/home/bss/igs/node_js/lib/node_modules/npm/node_modules/node-gyp/lib/configure.js:345:16)
gyp ERR! stack     at emitTwo (events.js:126:13)
gyp ERR! stack     at ChildProcess.emit (events.js:214:7)
gyp ERR! stack     at Process.ChildProcess._handle.onexit (internal/child_process.js:198:12)
gyp ERR! System Linux 2.6.32-431.el6.x86_64
gyp ERR! command "/home/bss/igs/node_js/bin/node" "/home/bss/igs/node_js/lib/node_modules/npm/node_modules/node-gyp/bin/node-gyp.js" "rebuild"
gyp ERR! cwd /home/bss/igs/node_modules/canvas
gyp ERR! node -v v8.12.0
gyp ERR! node-gyp -v v3.8.0
gyp ERR! not ok 
npm WARN enoent ENOENT: no such file or directory, open '/home/bss/igs/package.json'
npm WARN igs No description
npm WARN igs No repository field.
npm WARN igs No README data
npm WARN igs No license field.

npm ERR! code ELIFECYCLE
npm ERR! errno 1
npm ERR! canvas@1.6.13 install: `node-gyp rebuild`
npm ERR! Exit status 1
npm ERR! 
npm ERR! Failed at the canvas@1.6.13 install script.
npm ERR! This is probably not a problem with npm. There is likely additional logging output above.

npm ERR! A complete log of this run can be found in:
npm ERR!     /root/.npm/_logs/2018-10-16T06_17_21_541Z-debug.log