## How to setup everything to run tests:<br/>
1. Run ganache/ganache-cli<br/>
Run ```ganache``` (GUI) and config server and port to reflect what we have in ```./truffle-config.js```<br/>
or<br/>
Run ```npm run ganache:start``` in a terminal window in <project_folder>, it will start ganache-cli local blockchain on port 8545 by default.<br/>

2. Open new terminal window in <project_folder><br/>
3. Run npm command: ```npm run test```

NOTE: If you need to recompile smart contracts run the command: ```truffle compile --all```<br/>
```--all```: Compile all contracts instead of only the contracts changed since last compile.