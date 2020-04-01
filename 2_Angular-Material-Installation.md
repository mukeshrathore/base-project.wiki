To install angular Material, we will first install it in app and then declare it in lib peer dependencies.   
##installing angular material in app
`ng add @angular/material --project=base-app`    
please note here we are specifying version number same as angular core in package.json under base-app
below are some of the configs asked by npm tool while adding angular material   

? Choose a prebuilt theme name, or "custom" for a custom theme: Custom    
? Set up global Angular Material typography styles? Yes    
? Set up browser animations for Angular Material? Yes    

please note we are using 9.2 to have compliance with installation of angular application version 9.1 in case we are installing lower version then we need to use material version accordingly.

## adding peerDependencies to lib
adding cdk and material as peerDependency to lib  "@angular/cdk": "^9.2.0", "@angular/material": "^9.2.0"

## creating shared modules for angular material
`ng g m shared` -- creating shared module under lib project.


