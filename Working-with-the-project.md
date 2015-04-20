# Table of Contents
- [Mustache](#mustache)
- [Handlebars](#handlebars)
- [Less](#less)
- [Javascript](#javascript)
- [Folder structure](#folder-structure)

## Mustache

## Handlebars

## Less 

## JavaScript

## Folder structure
Frontend code structure for BB Prototype Website. Generated 14 March 2015 using [Frontend.md](http://github.com/animade/frontend-md)

### Stylesheets
````
src/
|
|- assets/
|
|  |- styles/
|
|    |- less/
|      |- _monitor-mq.less ___________________ # for monitor-mq.js
|      |- _order.less ________________________ # Required
|      |- _variables.less ____________________ # variables.less
|      |- buttons.less _______________________ # buttons.less
|      |- fonts.less _________________________ # fonts.less
|      |- footer.less ________________________ # footer.less
|      |- forms.less _________________________ # forms.less - sensible default form styles
|      |- global.less ________________________ # global.less
|      |- header.less ________________________ # header.less
|      |- layout.less ________________________ # layout.less
|      |- lists.less _________________________ # lists.less
|      |- type.less __________________________ # type.less
|      |- utilities-responsive.less __________ # 
|      |- utilities.less _____________________ # utilities.less
|
|      |- _mixins/
|        |- mixins-backgrounds.less __________ # RGBA Backgrounds
|        |- mixins-fluid.less ________________ # calculates a "fluid" (percentage) width (Ethan Marcotte: target / context = result method: http://alistapart.com/article/fluidgrids)
|        |- mixins-forms.less ________________ # reset button
|        |- mixins-gradients.less ____________ # Gradients
|        |- mixins-position.less _____________ # mixins-position.less
|        |- mixins-utilities.less ____________ # new image replacement see: http://www.zeldman.com/2012/03/01/replacing-the-9999px-hack-new-image-replacement
````

### Javascripts

````
src/
|
|- assets/
|
|  |- scripts/
|    |- _init.js _____________________________ # 
|
|    |- plugins/
|
|      |- validation/
|        |- 00-jquery.validate.js ____________ # 
|        |- 01-jquery.validate.methods.js ____ # 
|        |- 02-jquery.validate.unobtrusive.js  # NUGET: BEGIN LICENSE TEXT
|        |- 03-jquery.validate.unobtrusive.adapters.js  # Additional methods in jquery.validate.methods.js
|
|      |- combine/
|        |- jquery.quickouterwidth.js ________ # 
|        |- jquery.removestyle.js ____________ # 
|        |- jquery.reverse.js ________________ # 
|
|    |- modules/
|      |- modernizr.tests.js _________________ # 
|
|      |- combine/
|        |- _events.js _______________________ # 
|        |- _language.js _____________________ # 
|        |- _settings.js _____________________ # 
|        |- last-block.js ____________________ # 
|        |- menu.js __________________________ # 
|        |- monitor-mq.js ____________________ # 
|        |- no-transitions.js ________________ # 
|        |- page-classes.js __________________ # 
|        |- toggle-grid.js ___________________ # 
|        |- utilities.js _____________________ # 
|        |- viewport-resize.js _______________ # 
````
