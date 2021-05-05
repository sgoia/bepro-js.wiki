# Developing in Windows
A few quick tips saving you time and possibly headaches:<br/>

### 1. You will need [windows-build-tools](https://www.npmjs.com/package/windows-build-tools).<br/>
If you come across some environment setup issues with npm and node-gyp check the following:<br/>
[A Comprehensive Guide to Fixing Node-Gyp Issues on Windows](https://spin.atomicobject.com/2019/03/27/node-gyp-windows/)<br/><br/>
NOTE: If for some reason you just can not get your node-gyp to work, usually using ```visual studio 2015``` solves the problems because of node-gyp dependencies for that specific version.

### 2. In ```package.json``` file under "scripts" we have test command similar to this:<br/>
```javascript
"test": "./node_modules/.bin/mocha ./tests/index.js --timeout 3000000 --require babel-core/register --require babel-polyfill --reporter mocha-multi-reporters",
```
In windows use backslash for mocha and you will have it working, like this:<br/>
```javascript
"test": ".\\node_modules\\.bin\\mocha ./tests/index.js --timeout 3000000 --require babel-core/register --require babel-polyfill --reporter mocha-multi-reporters",
```