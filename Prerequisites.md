## Installing the required software
> Note: these instructions are currently for use on a Mac

### [Homebrew](http://brew.sh) (optional)
You can install Homebrew to manage packages via the command line with:
```sh
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

### [Node](http://nodejs.org)
Install NodeJS either using [the installer](http://nodejs.org) or via Homebrew with the following command: 
```sh
brew install node
```
_**Note:** this also installs [npm](https://www.npmjs.com)._

### [Bower](http://bower.io)
If you don’t have Bower installed globally on your machine, install it via npm:
```sh
sudo npm install -g bower
```

### [Grunt](http://gruntjs.org)
If you don’t have Grunt and the [Grunt command line tools](http://gruntjs.com/using-the-cli) installed globally on your machine, install it via npm:
```sh
sudo npm install -g grunt grunt-cli
```
_**Note:** you need `sudo` permissions for these global installations._

---

## The lazy three-liner...
```sh
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```
```
brew install node
```
```
sudo npm install bower grunt grunt-cli -g
```