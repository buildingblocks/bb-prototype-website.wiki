## Downloading the project template 
Download via a Git GUI (_[GitHub for Mac](https://mac.github.com), [GitHub for Windows](https://windows.github.com)_) or via command line with:
```sh
git clone git@github.com:buildingblocks/bb-prototype-website.git
```

## Installing dependencies
### Node packages
Once you have the project downloaded, change to the directory:
```sh
cd bb-prototype-website
```
and install all Node packages:
```sh
npm install
```

### Bower packages
Bower packages are installed via a `postinstall` hook after `npm install` has finished.


If installing Bower packages fails due to running `npm install` with admin privileges, manually re-run the command:
```sh
bower install
```

## Changing dependency installation location
Node packages are installed to the `node_modules` directory at the root of your project. This is Node's default location and currently can not be changed.

Bower packages are installed to the `bower_components` directory at the root of your project. This is Bower's default location but can be changed by editing `directory` in the `.bowerrc` config file.

## The lazy two-liner...
```sh
git clone git@github.com:buildingblocks/bb-prototype-website.git
```
```sh
cd bb-prototype-website && npm i
```