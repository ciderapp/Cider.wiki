| ⚠️ | **Please read the [support disclaimer](https://github.com/ciderapp/Cider/wiki/Support-Disclaimer) before continuing.** | ⚠️ |
|-------------  |-------------  |-------------  |


## How to Compile Cider
Follow the guide associated with your operating system.

<details>
<summary>Compiling on Windows-based Operating Systems</summary>

### Compiling on Windows-based Operating Systems

***

Install the required applications and run the commands shown below. Before you begin, open Windows Terminal/Powershell/CMD in a directory where it's safe to clone the repository.

***

#### Required Applications:
* [Node.js](https://nodejs.org/) (_Version 14 or later_)
* [Yarn](https://yarnpkg.com/) (_Optional - npm can be used._)
* [Git](https://git-scm.com/) (_Necessary for Cloning_)
* [windows-build-tools](https://github.com/nodejs/node-gyp#on-windows) (_Should be installed with Node.js through the chocolatey package manager. If you encounter issues related to Visual Studio or VS19, use this guide._)
***

#### Compiling Commands:
Firstly, choose which branch you want to compile from. The main branch is stable, and will not get constant updates. The develop branch is what the developers actively work on and can occasionally break. Run the command of your chosen branch below. This will clone the repository so you have local access to it.
##### Main Branch
```
git clone https://github.com/ciderapp/Cider.git
```
##### Development Branch
```
git clone --branch develop https://github.com/ciderapp/Cider.git
```
After that command has been completed, run the following (change yarn to npm if you decided to not install yarn):
```
cd Cider
yarn install
yarn run dist
```
If that command works successfully, the build has succeeded and you may find the executable (exe) file in the dist directory of where you cloned the repository. If you encounter issues, first try and research any of the errors, or ask for community support in the [Discord server](https://discord.gg/AppleMusic). The Cider development team may not provide support in certain cases. Refer to the support disclaimer for more information.

</details>

***

<details>
<summary>Compiling on Unix-like Operating Systems (macOS / Linux)</summary>

### Compiling on Unix-like Operating Systems (macOS / Linux)

***

Install the required applications and run the commands shown below. Before you begin, open Windows Terminal/Powershell/CMD in a directory where it's safe to clone the repository.

***

#### Required Applications:
* [Node.js](https://nodejs.org/) (_Version 14 or later_)
* [Yarn](https://yarnpkg.com/) (_Optional - npm can be used._)
* [Git](https://git-scm.com/) (_Necessary for Cloning_)
***

#### Compiling Commands:
Firstly, choose which branch you want to compile from. The main branch is stable, and will not get constant updates. The develop branch is what the developers actively work on and can occasionally break. Run the command of your chosen branch below. This will clone the repository so you have local access to it.
##### Main Branch
```
git clone https://github.com/ciderapp/Cider.git
```
##### Development Branch
```
git clone --branch develop https://github.com/ciderapp/Cider.git
```
After that command has been completed, run the following (change yarn to npm if you decided to not install yarn):
```
cd Cider
yarn install
yarn run dist
```
If that command works successfully, the build has succeeded and you may find the install file (AppImage, DMG, Snap etc.) in the dist directory of where you cloned the repository. If you encounter issues, first try and research any of the errors, or ask for community support in the [Discord server](https://discord.gg/AppleMusic). The Cider development team may not provide support in certain cases. Refer to the support disclaimer for more information.

</details>

***