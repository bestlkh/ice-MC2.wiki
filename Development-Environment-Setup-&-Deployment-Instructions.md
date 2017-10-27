```
Author(s): Jun Zheng (junthehacker)
Date: October 27th, 2017
When contributing, please add your name to authors list, and update the date.
```

* **Missing database setup instructions (please contribute if anyone have time).**

## Required Software

* Node.js, latest LTS version recommended.
* NPM, match your Node.js version.
* Less.js.
* File watcher for Less.js **[development environment only]**.

### Node.js
#### Linux
It is recommended for you to use NVM (Node Version Manager). Run the following command to install NVM.
```bash
$ curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.33.6/install.sh | bash
```
After successful installation, restart terminal, run `nvm install --lts` to install the latest LTS release.

#### macOS & Windows
Simply download the installer on `https://nodejs.org/en/`.

### NPM
NPM (Node Package Manager) should already been installed. Run `nvm -v` to verify.

### Less.js
#### Linux, macOS & Windows
We use Less for all stylesheets, so you have to install Less.js. Run the following command to install Less.js globally.
```bash
$ npm install less -g
```
Run `lessc -v` to verify your install.
```bash
jun@192:~/shared$ lessc -v
lessc 2.7.3 (Less Compiler) [JavaScript]
```