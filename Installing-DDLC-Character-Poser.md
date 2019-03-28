# Binaries
Installers for Windows can be found on [Releases page](https://github.com/catink123/ddlc-cp/releases). There are no Linux or macOS installers at the moment.
# Building from source
## Cloning and Running
First, you need to clone this repository with git
```
$ git clone https://github.com/catink123/ddlc-cp 
```
Then install all of the required packages with NPM
```
$ npm install
```
You can run ddlc-cp by typing this
```
$ npm start
```
Or you can run in Visual Studio Code with *Electron: Main* launch option or simply pressing F5.

**BUT!** In order for ddlc-cp to run properly in debug mode from source, you need to change *pr* variable in *main.js* file in *js* folder
```javascript
let pr = ""
```
If you plan for building binaries of ddlc-cp, you need to change this variable value to `"../"`
```javascript
let pr = "../"
```
## Building binaries
To build binaries you will need *electron-builder* NPM package. Install it with this command
```
$ npm i -g electron-builder
```
On Linux you might need additional privileges. In this case you can run this command with `sudo`
After you've installed *electron-builder*, run it
```
$ electron-builder
```
Building takes time, so grab yourself a cup of coffee or tea and wait until it finishes.
After building finishes and *electron-builder* exits, you can look for unpacked binaries and installer in *dist* folder in ddlc-cp root folder.