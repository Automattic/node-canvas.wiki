  PS D:\_Project\text1> npm  --save install canvas


  > canvas@1.6.10 install D:\_Project\text1\node_modules\canvas

  > node-gyp rebuild


  D:\_Project\text1\node_modules\canvas>if not defined npm_config_node_gyp (node "C:\Program Files\nodejs\node_modules\npm\node_modules\npm-lifecycle\node-gyp-bin\\..\..\node_modules\node-gyp\bin\node-gyp.js" rebuild )

  else (node "C:\Program Files\nodejs\node_modules\npm\node_modules\node-gyp\bin\node-gyp.js" rebuild )

  Warning: Missing input files:

  C:\GTK\bin\libfreetype-6.dll

  在此解决方案中一次生成一个项目。若要启用并行生成，请添加“/m ”开关。

  C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\Microsoft.Cpp.InvalidPlatform.Targets(23,7): error MSB8007: The Platform for project 'canvas.vcxproj' is invalid.  Platform='x64'. You may be seeing this message becau

  se you are trying to build a project without a solution file, and have specified a non-default Platform that doesn't exist for this project. [D:\_Project\text1\node_modules\canvas\build\canvas.vcxproj]

  gyp ERR! build error

  gyp ERR! stack Error: `C:\Windows\Microsoft.NET\Framework\v4.0.30319\msbuild.exe` failed with exit code: 1

  gyp ERR! stack     at ChildProcess.onExit (C:\Program Files\nodejs\node_modules\npm\node_modules\node-gyp\lib\build.js:258:23)

  gyp ERR! stack     at emitTwo (events.js:126:13)

  gyp ERR! stack     at ChildProcess.emit (events.js:214:7)

  gyp ERR! stack     at Process.ChildProcess._handle.onexit (internal/child_process.js:198:12)

  gyp ERR! System Windows_NT 10.0.14393

  gyp ERR! command "C:\\Program Files\\nodejs\\node.exe" "C:\\Program Files\\nodejs\\node_modules\\npm\\node_modules\\node-gyp\\bin\\node-gyp.js" "rebuild"

  gyp ERR! cwd D:\_Project\text1\node_modules\canvas

  gyp ERR! node -v v8.11.1

  gyp ERR! node-gyp -v v3.6.2

  gyp ERR! not ok

  npm WARN text1@1.0.0 No description

  npm WARN text1@1.0.0 No repository field.


  npm ERR! code ELIFECYCLE

  npm ERR! errno 1

  npm ERR! canvas@1.6.10 install: `node-gyp rebuild`

  npm ERR! Exit status 1

  npm ERR!

  npm ERR! Failed at the canvas@1.6.10 install script.

  npm ERR! This is probably not a problem with npm. There is likely additional logging output above.


  npm ERR! A complete log of this run can be found in:

  npm ERR!     C:\Users\yangheng\AppData\Roaming\npm-cache\_logs\2018-04-27T09_45_16_307Z-debug.log

  PS D:\_Project\text1>
  