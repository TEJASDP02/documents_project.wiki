
# 2.1 Setup React application on Server and Document it on Wiki


### React application
### Pre-requisite  
install node v14.17.0 and 6.14.13 on server

### **Installation**  
```
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.1/install.sh | bash
bash ----- refresh the system to load the configurations
nvm install 14.17.0
node -v
npm -v
set PATH in ~/.bashrc
which node ---- /root/.nvm/versions/node/v14.17.0/bin/node
export PATH="$PATH:/root/.nvm/versions/node/v14.17.0/bin"
source ~/.bashrc
```
### **CMD’s  used** 

Deploy react zip code in the server , unzip it and use following cmd 
```
frontend]# ls
EQ2021-master  EQ2021-master.zip
[root@2024-server frontend]# curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.1/install.sh | bash
% Total % Received % Xferd Average Speed Time Time Time Current

[root@2024-server frontend]# nvm install 14.17.0
bash: nvm: command not found
[root@2024-server frontend]# bash
[root@2024-server frontend]# nvm install 14.17.0
[root@2024-server frontend]# node -v
v14.17.0
[root@2024-server frontend]# npm -v
6.14.13
```
This verifies installation!




## Errors


### **Error/stack  tree**  
```
npm install
npm WARN deprecated tar@2.2.2: This version of tar is no longer supported, and will not receive security updates. Please upgrade asap.
npm WARN deprecated fsevents@1.2.13: The v1 package contains DANGEROUS / INSECURE binaries. Upgrade to safe fsevents v2
> snappy@6.3.5 install /home/Celestial/frontend/EQ2021-master/node_modules/snappy
> prebuild-install || node-gyp rebuild
/usr/bin/env: ‘node’: Permission denied
/usr/bin/env: ‘node’: Permission denied
> node-sass@4.12.0 install /home/Celestial/frontend/EQ2021-master/node_modules/node-sass
> node scripts/install.js
sh: node: command not found
npm WARN optional SKIPPING OPTIONAL DEPENDENCY: fsevents@^1.2.7 (node_modules/chokidar/node_modules/fsevents):
npm ERR! code ELIFECYCLE
npm ERR! syscall spawn
npm ERR! file sh
npm ERR! errno ENOENT
npm ERR! node-sass@4.12.0 install: `node scripts/install.js`
npm ERR! spawn ENOENT
npm ERR!
npm ERR! Failed at the node-sass@4.12.0 install script.
npm ERR! This is probably not a problem with npm. There is likely additional logging output above.
npm ERR! A complete log of this run can be found in:
npm ERR! /root/.npm/_logs/2024-02-14T10_46_04_646Z-debug.log
```


https://www.janbasktraining.com/community/python-python/installing-nodejs-sh-node-command-not-found-error

_**solution:**_  

sudo apt-get install nodejs  

For npm:  

sudo apt-get install npm  




### **error :**
[..................] | fetchMetadata: sill resolveWithNewModule npm-conf@1.1.3 checking installable status
npm WARN deprecated gulp-util@3.0.8: gulp-util is deprecated -   


Replace it, following the guidelines at https://medium.com/gulpjs/gulp-util-ca3b1f9f9ac5  
/root/.nvm/versions/node/v10.8.0/bin/pngquant -> /root/.nvm/versions/node/v10.8.0/lib/node_modules/pngquant-bin/cli.js

> pngquant-bin@5.0.0 postinstall /root/.nvm/versions/node/v10.8.0/lib/node_modules/pngquant-bin  
> node lib/install.js
```
sh: 1: node: Permission denied
npm ERR! file sh
npm ERR! code ELIFECYCLE
npm ERR! errno ENOENT
npm ERR! syscall spawn
npm ERR! pngquant-bin@5.0.0 postinstall: `node lib/install.js`
npm ERR! spawn ENOENT
npm ERR!
npm ERR! Failed at the pngquant-bin@5.0.0 postinstall script.
npm ERR! This is probably not a problem with npm. There is likely additional logging output above.

npm ERR! A complete log of this run can be found in:
npm ERR!     /root/.npm/_logs/2018-08-12T18_08_02_197Z-debug.log
```

### **error :**   
**node: command not found**


_**solutions:**_   
```
npm config set user 0
npm config set unsafe-perm true
```

### **error:**   
**sh: 1: node: Permission denied**

https://stackoverflow.com/questions/51811564/sh-1-node-permission-denied
https://stackoverflow.com/questions/15511500/cannot-find-node-gyp
```
npm install -g node-gyp
```
https://stackoverflow.com/questions/13593902/node-command-not-found


So this worked for me
```
npm config set user 0
npm config set unsafe-perm true
```

Cmd’s used
``` 
node -v
npm config set user 0
npm config set unsafe-perm true
npm install
```
### error :  
**Error: Can't resolve '../image/setup.svg'**
```
npm start
> equilibrium_web@11.0.1 start /home/Celestial/frontend/EQ2021-master
> gulp build:dev && gulp start:dev --open
[13:45:13] Requiring external module @babel/register
[13:45:15] Using gulpfile /home/Celestial/frontend/EQ2021-master/gulpfile.babel.js
[13:45:24] Error in plugin "webpack-stream"
Message:
./src/components/NavBar.js
Module not found: Error: Can't resolve '../image/setup.svg' in '/home/Celestial/frontend/EQ2021-master/src/components'
resolve '../image/setup.svg' in '/home/Celestial/frontend/EQ2021-master/src/components'
using description file: /home/Celestial/frontend/EQ2021-master/package.json (relative path: ./src/components)
Field 'browser' doesn't contain a valid alias configuration
using description file: /home/Celestial/frontend/EQ2021-master/package.json (relative path: ./src/image/setup.svg)
no extension
Field 'browser' doesn't contain a valid alias configuration
/home/Celestial/frontend/EQ2021-master/src/image/setup.svg doesn't exist
.wasm
Field 'browser' doesn't contain a valid alias configuration
/home/Celestial/frontend/EQ2021-master/src/image/setup.svg.wasm doesn't exist
.mjs

Details:
domainThrown: true
[13:45:24] 'build:dev' errored after 9.09 s
npm ERR! code ELIFECYCLE
npm ERR! errno 1
npm ERR! equilibrium_web@11.0.1 start: `gulp build:dev && gulp start:dev --open`
npm ERR! Exit status 1
npm ERR!
npm ERR! Failed at the equilibrium_web@11.0.1 start script.
npm ERR! This is probably not a problem with npm. There is likely additional logging output above.
npm ERR! A complete log of this run can be found in:
npm ERR! /root/.npm/_logs/2024-02-15T18_45_24_461Z-debug.log
```

**solutions :**   
_**Note:**_ use develop branch, then this error will not come 

vim NavBar.js ---- setup.svn not found

either changed Setup.svn to setup.svn -in src/image/

but i changed in Navbar.js file
```
import Setup from '../image/setup.svg';
to 
import Setup from '../image/Setup.svg';
```

npm start ------- working successfully on 8085

```
npm start
> equilibrium_web@11.0.1 start /home/Celestial/frontend/EQ2021-master
> gulp build:dev && gulp start:dev --open
[13:52:23] Requiring external module @babel/register
[13:52:25] Using gulpfile /home/Celestial/frontend/EQ2021-master/gulpfile.babel.js
[13:52:25] Starting 'build:dev'...
(node:1357119) DeprecationWarning: Tapable.plugin is deprecated. Use new API on `.hooks` instead
(Use `node --trace-deprecation ...` to show where the warning was created)
Listening on 8085...
webpack built c9001244b86897f315dc in 6663ms
```



Configured this in nginx(reverse proxy) and also used the certificates.  

We can access react application via link:- https://eqx.breakfront.com/login  





_**Note :-**_ if we use develop branch the above error will not come so i think develop needs to be merged with main.??




### Error while login

**There was CORS when we were trying to login!**
![](https://github.com/TEJASDP02/documents_project/blob/main/react%201.png)


The CORS issue was handled at nginx(ngin.conf) level, we used the headers that were needed to allow cross origin, and for security purpose only specific ip i.e., ip of the server is allowed.  

_**Note:-**_ old domain used in the code should be changed with new domain i.e.., https://eqx.breakfront.com/login  

Following is the ss where changes needs to be done !  
![](https://github.com/TEJASDP02/documents_project/blob/main/react%202.png)

