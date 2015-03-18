## Installing the required software
_**Note:** the majority of these instructions are for use on a Mac. Windows instructions are included where appropriate._

#### Open up a terminal prompt on a Mac or Powershell on a Windows machine.

### 1.  [Homebrew](http://brew.sh) (Mac - optional)
You can install Homebrew to manage packages via the command line with:
```sh
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

### 2. [Node](http://nodejs.org)
Install NodeJS either via Homebrew with the following command: 
```sh
brew install node
```
or using [the installer](http://nodejs.org) (on Windows).
_**Note:** this also installs [npm](https://www.npmjs.com)._

### 3. [Bower](http://bower.io)
If you don’t have Bower installed globally on your machine, install it via npm:
```sh
sudo npm install -g bower
```
_**Note:** For Windows machines, drop the `sudo`, but you may have to run Powershell as Administrator to install the module globally._

### 4. [Grunt](http://gruntjs.org)
If you don’t have Grunt and the [Grunt command line tools](http://gruntjs.com/using-the-cli) installed globally on your machine, install it via npm:
```sh
sudo npm install -g grunt grunt-cli
```

---

## The lazy three-liner... 
(sorry, Mac only)
```sh
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```
```
brew install node
```
```
sudo npm i bower grunt grunt-cli -g
```