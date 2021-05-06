## How to setup everything to run tests:<br/>
1. Run ganache/ganache-cli (install manually any of them, none are included in npm package.json file)<br/>
Run ```ganache``` (GUI) and config server and port to reflect what we have in ```./truffle-config.js```<br/>
or<br/>
Run ```ganache-cli``` in a terminal window, you also have options to set port with ```-p``` / ```--port``` flag, defaults to 8545.<br/>

2. Open new terminal window in <project_folder><br/>
3. Run npm command: ```npm run pretest```
4. Run npm command: ```npm run test```

NOTE: If you need to recompile smart contracts run the command: ```truffle compile --all```<br/>
```--all```: Compile all contracts instead of only the contracts changed since last compile.