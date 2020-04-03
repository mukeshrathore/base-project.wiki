## Adding custom Fonts and using them
Custom fonts can be added under 'projects/base-app/src/assets/fonts/' location and declare them in index.html eg:
    
`<!-- material icons -->`    
`<link href="https://fonts.googleapis.com/icon?family=Material+Icons" rel="stylesheet">`    
`<!-- material fonts -->`    
`<link href="https://fonts.googleapis.com/css?family=Roboto:300,400,500&display=swap" rel="stylesheet">`    
Please remove above google font if you are using your custom fonts.

## Creating theme.scss
Since every application have their own theme and styles, we are creating theme on application level instead of library level. Create new file 'theme.scss' which would be on same level as of styles.scss.
    
## declaring theme.scss in angular.json
            `"styles": [
              "projects/base-app/src/theme.scss",
              "projects/base-app/src/styles.scss"
            ],`
there would be 2 instances where we need to add theme.scss in angular.scss
    
## creating custom theme in theme.scss
remove theme configuration from styles.scss and add below lines of code in theme.scss    
* creating palette
``




