## angular version upgrade
Option 1: Please refer [angular Update](https://update.angular.io/) site for upgrading current angular version to updated one.    
Option 2: In case Angular update command doesn't work please follow below steps:
1. Remove the existing global angular code: `npm uninstall -g @angular/cli`
2. clean npm cache: `npm cache clean --force`
3. verify cache whether its empty or not: `npm cache verify`. Verify output also shows the path where npm cache resides. e.g. (~\AppData\Roaming\npm-cache\).. if ache is not empty(Content verified:0(0 bytes)) then go to path of physical drive and remove contents under 'npm-cache' folder and try verifying the cache content again with the help of command.
4. install anfular globally by `npm install -g @angular/cli`.
5. after installation,please check version using the command:`ng --version`
6. create a new application using same parameters as shown in [Basic setup wiki page]() 