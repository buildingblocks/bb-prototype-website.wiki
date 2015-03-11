## Updating the template
When you make changes to the build process please run `npm test` before pushing. 

If creating a [pull request](https://github.com/buildingblocks/bb-prototype-website/pulls), make sure the [Travis build](https://travis-ci.org/buildingblocks/bb-prototype-website) has passed before submitting it (this is shown when you initiate the request).

## Adding dependencies
### Node packages
When installing any new Node packages use the command:
```
npm install <package> --save
``` 
or
```
npm install <package> --save-dev
```
To save in `package.json`.

### Bower packages
When installing any new Bower packages use the command:
```
bower install <package> --save
``` 
or
```
bower install <package> --save-dev
```
To save in `bower.json`.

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