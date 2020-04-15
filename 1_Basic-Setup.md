Step 1: Installing angular CLI globally
`npm install -g @angular/cli`
in current case we are installing 9.1.   
    
Step 2: Creating GitHub repo `file--> New repository`    
* name: 'base-project',    
* description:'base project to showcase base-lib and base-app integration and CRUD operation'   
* local path: as per your choice under github folder      

Initialize this repository with     
* README: false,   
* Git ignore: false // angular provides its own gitignore file
* license: MIT(as per your choice)

Step 3: Setting up base-project for Application    
`ng new base-project --createApplication=false --skipTests=true --style=scss --routing=true --minimal=false --directory=./`    
in above command we are using base-project as shell/base folder name. The developer can have any name of his/her choice.
we have `--directory` flag to create new project under repo without creating another folder.
    
error encountered : `"npm ERR! Unexpected end of JSON input while parsing near '....2.7"},"dist":{"integ'"`    
Solution worked at my end. -->     
1. `npm cache clean –force`
2. `npm cache verify` // verify the cache size after clean. it has to be 0 before moving to next step otherwise run the clean command again.
4. remove node-modules folder and package.lock.json if created.
3. `npm install` // to install node-modules again

Step 4: Setting up Library    
`ng generate library base-lib --style=scss --skipTests=true`    
Unknown option: '--style'    
Unknown option: '--skipTests'    
If you face `--style` and `--skipTests` as unknown options then remove those flags and try executing the command again. By default prefix is 'lib' you can add custom prefix with `--prefix` flag.   

Step 5: Generating base-app under Projects    
`ng generate application base-app --routing=true --style=scss`    
use the above command to generate base-app along side of base-lib. `--skipTests=true` flag can be added if project requirement is to skip unit testing of application.   

Step 6: building library under watch mode    
`ng build --project=base-lib --watch`    
Here if we encounter node-sass issue, we can create "node-modules/vendor/win32-x64-64/" folder and place "binding.node" file and start building lib code. Please note "win32-x64-64" name depends on the binding.node file version.

Step 7: Building Application    
For build use `ng build --project=base-app --prod` command for building prod build for application.    

Step 8: Library Schematics for specifying styleext=scss and ignoring spec file generation    
since `-style=scss` and `--skipTests=true` flags didn't worked while generating library and there were no schematics generated in angular.json under lib configs so we are copy pasting schematics from base-app to lib configs.
`      "schematics": {
        "@schematics/angular:component": {
          "style": "scss"
        }`    

TO DO: Adding npmrc file contents and node-sass file in enterprise level, setting up proxy.config.ts

