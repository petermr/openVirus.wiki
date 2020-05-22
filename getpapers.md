# getpapers

### primary URL
https://github.com/ContentMine/getpapers

### purpose
queries a repository with RESTful API and downloads content in bulk

### documentation. 
overview and installation https://github.com/ContentMine/getpapers/blob/master/README.md
Includes one example

### installation 
While installation of  `Node.js` Outcome after command was Error: Access to the registry path is denied.
Issue resolved after running 'nvm use 7' and changing permission controls in windows.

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


We have 2 alternatives.

### usefulness 
help in downloading large files with full text content in bulk at a short time duration.

### Installation problems
Error: access to the registry path is denied

### Usage problems
Error: the syntax of the command is incorrect

#### Windows

### More examples

#### Some EPMC queries
(please add some queries involving DATE, OR, AND, NOT)

## tester experiences:

### testers
Kareena Singh

### operating system
Windows 10

### installation of node

#### source of instructions
Instructions followed: https://github.com/ContentMine/getpapers/blob/master/README.md
*KS: suggest you give the commands and a small amount of output* 

#### installation of node
successful

#### installation problems
* (KS, please give the precise message, Thx)
```
Error: Access to the registry path is denied
```
....
* reason
 insufficient privileges to install (requires "root")

* solution
 - https://medium.com/@github.gkarthiks/how-to-install-nodejs-and-npm-in-non-admin-access-windows-machines-102fd461b54c
KS - explain what has to be done and what you did

 - commands issued : 'npm install --global getpapers'
KS these should be backticks `...`

#### test of installation
 *successful*
```
node --version
version 11.11.0
```

### installation of getpapers
 etc.
*KS - need to fill this in*

#### source of instructions

#### installation steps

#### installation problems

#### test of installation