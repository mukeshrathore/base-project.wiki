Welcome to the base-project wiki!

step1: installing angular cli globally
`npm install -g @angular/cli`
in current case we are installing 9.1.   
step2: creating GitHub repo `file--> New repository`    
name: 'base-project',    
description:'base project to showcase base-lib and base-app integration and CRUD operation'   
local path: as per your choice under github folder
initialize this repository with README: false,   
Git ignore: false // angular provides its own gitignore file
license: MIT(as per your choice)

step3: setting up base-project for application    
`ng new base-project --createApplication=false --skipTests=true --style=scss --routing=true --minimal=false --directory=./`    
in above command we are using base-project as shell/base folder name. The developer can have any name of his/her choice.
we have --directory flag to create new project under repo without creating another folder.
