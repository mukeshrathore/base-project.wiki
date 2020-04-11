## Module Description
Core Module will have following components:
1. Header
2. Footer
3. Navigation

Security folder falls under core module and it will have following .ts files
1. authentication service
2. route guard

Another folder 'route-error-handler' is part of the core module and will have following components:
1. access-denied
2. page-not-found
3. session-timeout

##Module Create Command
`ng generate module core` and its short-hand command is `ng g m core`
generate component inside by using `ng g c header` command.
use similar command for creating other components.

## using respective components
declare respective component and export it from core module. Import core module in app.module.ts. In case you are using any material component in any component then import lib module in core module as well.

## using app version from package.json
"version" attr in package.json denotes our application version and whenever we push new changes to lower environments i.e. dev, sit, or uat we need to update our application to reflect that we have done some changes. Updated app version 