# getpapers

### primary URL
https://github.com/ContentMine/getpapers

### purpose
queries a repository with RESTful API and downloads content in bulk

### documentation. 
overview and installation https://github.com/ContentMine/getpapers/blob/master/README.md
For example https://github.com/petermr/tigr2ess/blob/master/getpapers/OVERVIEW.md

### installation 
Installation of `getpapers`involves steps for every operation system.

Instructions followed: https://github.com/ContentMine/getpapers/blob/master/README.md

See also:
https://github.com/petermr/tigr2ess/blob/master/installation/INSTALLATION.md

### example of use
Simple:
https://github.com/ContentMine/getpapers/blob/master/README.md

For a full example:
https://github.com/petermr/tigr2ess/tree/master/getpapers

### comments

* `getpapers` uses a headless browser (`Phantom.js`) which still works but is no longer maintained. It is customised for `EPMC`, `IEEE`, `Crossref` and ?`arXiv`. It needs a RESTful API.
* the query syntax is different on different sites. Also escape characters (`"` or `'`)
* default query format is EPMC


### usefulness 
help in downloading large files with full text content in bulk at a short time duration.

### Installation problems
Users can face various problems during the installation process of `getpapers`. They may encounter errors in their process. Follow the instructions and in case of any installation problem, post an issue about the same in the issue section, or refer to an existing issue if it matches the problem.


### Usage problems
For users facing any usage problems in `getpapers` they can create an issue regarding the same or may refer the existing ones.

#### Windows

### More examples

#### Some EPMC queries
(please add some queries involving DATE, OR, AND, NOT)

## tester experiences:

### tester 1
Kareena Singh

### operating system
Windows 10

#### INSTALLATION PROCESS

### (1) Installation of `nvm-windows`
### source of instructions
https://github.com/petermr/tigr2ess/blob/master/installation/windows/INSTALLATION.md

### steps of installation

Go to the downloads page and download latest version of `nvm-setup.zip.`

Unzip the downloaded file and run the included installer.

### installation
successfully installed and run

### (2) Installation of node

#### source of instructions
https://github.com/petermr/tigr2ess/blob/master/installation/windows/INSTALLATION.md

#### steps of installation
Open your command prompt, and run the following commands one after the other.

nvm install 7
nvm use 7.10.1

#### installation of node
successful

#### installation problems
The following installation problem occured when I put node installation command in command line 

```
Error: Access to the registry path is denied
```

* reason
 insufficient privileges to install (requires "root" permission in windows)

* solution
 - https://medium.com/@github.gkarthiks/how-to-install-nodejs-and-npm-in-non-admin-access-windows-machines-102fd461b54c
The problem occurred because i required "root" or "superuser". If this is your own machine you can probably get this permission.
Using the link provided, I was able to find solution to my problem and the issue was resolved after following the instructions given.

 - commands issued : `npm install --global getpapers`


#### test of installation
 *successful*
```
node --version
version 11.11.0
```

### (3) Installation of `getpapers`

#### source of instructions
https://github.com/petermr/tigr2ess/blob/master/installation/windows/INSTALLATION.md

#### installation steps
Run the following command at command prompt:

npm install --global getpapers
Now run the command getpapers at the command prompt, and you should see something as below:

![](https://user-images.githubusercontent.com/65625564/82546656-15a80300-9b76-11ea-8da6-1ad307dd3125.png)

#### installation problems

none reported

#### test of installation

You can run the test of installation by putting the command getpapers --version
If you get the following, then installation is succesful.
0.4.17


**Tester 2**

Lakshmi Devi Priya

**Operating System**

Windows 10

**Installation of node**

_source of instruction_

Instructions from:
https://github.com/ContentMine/blob/master/README.md

_installation of node_
Successful

_test of installation_
Successful

`C:\Users>node -v`
`v12.16.3`

**Installation of getpapers**

_source of instruction_

Instructions from:
https://github.com/ContentMine/blob/master/README.md

_installtion of getpapers_

Successful

_installation problems_

`C:\Users>$ npm install --global getpapers`

`$ is not recognized as an internal or external command,`

`operable program or batch file.`

* '$' is not a part of the command(it's UNIX prompt).

* So just try as

`npm install --global getpapers`

* getpapers is installed.

_test of installation_

Use

`C:\Users>getpapers --help`

* The options used for getpapers are viewed.

* Installed getpapers.