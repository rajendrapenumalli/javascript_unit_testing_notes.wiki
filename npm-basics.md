### npm basic commands
* npm-init
* npm-version
* npm-config
* npm-help
* npm-install
* npm-publish
* npm-uninstall

### package.json


***

#### Using Desired Version of npm
##### Solution: nvm (Node Version Manager)
* nvm is a simple bash script to manage multiple active node.js versions. — NVM, Github
* Download latest LTS nvm using command : wget -qO- https://raw.githubusercontent.com/creationix/nvm/v0.34.0/install.sh | bash
* verify the command : 
```
command -v nvm
```
* to list all available LTS versions of Node.js:
```
nvm ls-remote
```

* Shows you all installed versions available locally on your machine.
```
nvm ls
```

* to Install latest version of node
```
nvm install node
```

* to Install latest specific version of node
```
nvm install 8.15.1
```

* to use latest specific version of node
```
nvm use 8.15.1
```

*  Reference: https://itnext.io/nvm-the-easiest-way-to-switch-node-js-environments-on-your-machine-in-a-flash-17babb7d5f1b

***
  

### References
* https://docs.npmjs.com/files/package.json#dependencies
* https://requirejs.org/docs/api.html#jsfiles