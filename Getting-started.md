## Required software
This paragraph describes the required software to use the React‑template and set up a development environment.

### NodeJs
The React‑template utilizes NodeJs and its npm (Node package manager), which is included in installers available for most common operating systems. The npm is required to download the dependencies of the project template. This documentation assumes that the option to add the npm command to the PATH system variable is left active during the installation.

### Gulp cli
The React‑template utilizes the Gulp task runner. If not already installed, it is recommended to install the Gulp Command Line Interface (Gulp cli) globally, running from a command line the command:
`npm install --global gulp-cli`

***

## Restoring dependencies
Once the source code has been downloaded locally, it is necessary to restore the dependencies for the NodeJs tasks, which is achieved by running the _npm install command_ in the root folder of the project template, where the packages.json file resides.
`npm install`

## Testing the Gulp tasks
Once the npm install command completes, verify that the Gulp tasks may be run by issuing this terminal command:
`gulp public-build`, which should display an output like the one of the picture below:
[![public-build](http://robertoprevato.github.io/demos/react-template/images/gulp-build.png)](http://robertoprevato.github.io/demos/react-template/images/gulp-build.png)
