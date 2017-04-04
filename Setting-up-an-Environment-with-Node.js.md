**Node Getting Started!**
===================



----------


First things first! Choose an editor.
-------------

I'll make it easy VS Code[A great lightweight editor with a ton of plugins.](https://code.visualstudio.com/)

**Standardize Layout**
In VS config add the editorconfig plugin [learn more](https://marketplace.visualstudio.com/items?itemName=EditorConfig.EditorConfig)

[NSP Check node packages for security issues.](https://nodesecurity.io/)
npm install -g nsp
nsp check 


**Share your application with others using** 
now, surge, localtunnel, surge
Using local tunnel
npm install localtunnel -g
$lt -p 3000
>your url is: https://jrhibrpclw.localtunnel.me -- these will be created dynamically

**NPM Scripts**
 "scripts": {
    "start": "npm-run-all --parallel security-check start-up",
    "prestart": "babel-node build-scripts/startMsg.js", //babel-node
    "start-up": "babel-node build-scripts/srcServer.js",
    "security-check": "nsp check",
    "localtunnel": "lt -p 3000",
    "share": "npm-run-all --parallel security-check start-up localtunnel"
  },
  Note that babel is a transpiler to shim in new feature for ES support