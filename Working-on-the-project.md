## Contributing
In lieu of a formal styleguide, take care to maintain the existing coding style.

- Install [editorconfig-sublime](https://github.com/sindresorhus/editorconfig-sublime) for [Sublime Text](http://www.sublimetext.com) to help with consistent code formatting.
- Commit messages loosely adhere to [these guidelines](https://github.com/angular/angular.js/blob/master/CONTRIBUTING.md#commit).
- Versioning adheres to [Semver](http://semver.org).

## Pull requests
If creating a [pull request](https://github.com/buildingblocks/bb-prototype-website/pulls), make sure the [Travis build](https://travis-ci.org/buildingblocks/bb-prototype-website) has passed before submitting it (this is shown when you initiate the request).

## Updating the build process
When you make changes to the build process please run `npm test` before pushing. 

## Adding dependencies
### Bower packages
When installing any new Bower packages use the command:
```sh
bower install <package> --save
``` 
or
```sh
bower install <package> --save-dev
```
To save in `bower.json`.

### Node packages
When installing any new Node packages use the command:
```sh
npm install <package> --save
``` 
or
```sh
npm install <package> --save-dev
```
To save in `package.json`.

## Updating devDependencies in `package.json`
To report what dev dependencies need updating use the command:
```sh
grunt devUpdate:report
```
To be prompted before updating each dev dependency use the command:
```sh
grunt devUpdate:prompt
```
To force update all dev dependencies use the command:
```sh
grunt devUpdate:force
```