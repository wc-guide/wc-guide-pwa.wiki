# Getting started

This is a JavaScript Application based on [vueJS](https://vuejs.org/) and uses [nodeJS](https://nodejs.org/en/) and [webpack](https://webpack.github.io/) for the build process.

## Folder structure
```
root
|__.npm // some nodeJS tasks called inside package.json
|__src // source files for the processes
|  |__app // .js and .vue files for the App
|  |__fonts // static assets, will be moved to dist/assets/fonts/ during build
|  |__icons // svg icons, will be used for the src/app/components/globals/Icon.vue Component 
|  |__img // static assets, will be moved to dist/assets/img/ during build
|  |__styles // ITCSS Structure for the .scss files
|  
|  .env // if you use the .npm/deploy.js task you need do define the following env variables: FTP_USER, FTP_PASSWORD,  FTP_HOST, FTP_PORT, FTP_LOCALROOT (/../dist), FTP_REMOTEROOT
|  app.json // global ap settings
|  package.json // the package used for node and npm
| webpack.config.babel.js // the webpack config written in es6
```
## Installation
Make sure you have nodeJS and the package manager (npm) installed globally: [Download](https://nodejs.org/en/download/)  
This app was created using Node Version 10.

Now you can clone the repo to you local device and run `npm install`.  
This will create a `node_modules` folder with all the external packages.

It also uses [Livereload](http://livereload.com/) to sync changes with your browser.

## Build
There are several tasks configured:
* `npm start`: starts the development build process and the file watcher
* `npm prod`: runs the production build
* `npm update`: runs .npm/updatePackage.js script. It basicly just updates the package.json version and the version inside the src/version.json
* `npm deploy`: it updates the version, runs the production build and uploads everything to the FTP Server (.npm/deploy.js)



