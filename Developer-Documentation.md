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
|  webpack.config.babel.js // the webpack config written in es6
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

## Basic principles
* This project does not use any type-system. So it's plan JavaScript (es6). 
* [Babel](https://babeljs.io/) width `@babel/preset-env` is used to provide a es5 fallback for older browsers.

## VueJS
The Project is based on [vueJS 2](https://vuejs.org/) and uses the [template syntaxt](https://vuejs.org/v2/guide/syntax.html) where each component has it's own file. 

Additionally it uses mainly the following libraries:
* **[Vue Router](https://router.vuejs.org/)**: for routing
* **[Vuex](https://vuex.vuejs.org/)**: global state management
* **[Vue I18n](https://kazupon.github.io/vue-i18n/)**: Translation management

## Offline first approach
The app tries to follow an offline-first approach. That means, the main functionielities should work even if the use is offline. Therefore it creates a service-worker (more on the PWA-topic) and also uses the indexedDB.

### IndexedDB
IndexedDB is a Non-relational database (an Object Store) inside the Browser.  
This app uses [idb](https://www.npmjs.com/package/idb) as an abstraction layer on top of the indexedDB: https://github.com/wc-guide/wc-guide-pwa/blob/master/src/app/store/storeDB.js  
All entries and pages together with user settings are stored there. That also means that whenever the user requests data, the data inside the indexedDB will be returned first and afterwards it will pass the request to the network (instant response). 

## PWA
This app is served as a PWA. That means its designed to work offline and generates a manifest.json to make it installable.

### Manifest.json
It uses a webpack-plugin called [WebpackPwaManifest](https://www.npmjs.com/package/webpack-pwa-manifest) that will create and inject a manifest.json based on the values passed inside the [webpack config](https://github.com/wc-guide/wc-guide-pwa/blob/master/webpack.config.babel.js#L169).

### Service-Worker
The service-worker.js is generated and injected using `GenerateSW` from [workbox-webpack-plugin](https://developers.google.com/web/tools/workbox/modules/workbox-webpack-plugin). Inside the [webpack config](https://github.com/wc-guide/wc-guide-pwa/blob/master/webpack.config.babel.js#L186) there are several runtime caching strategies in addition to the WorkBox default settings.

## Content
"dynamic" content is served from a [different repository](https://github.com/wc-guide/wc-guide-pwa-content/). The main idea is to have content that can be changed without requiring a rebuild of the whole app.

Since the WC-Guide is multilingual, there is [one file that defines all possible languages](https://github.com/wc-guide/wc-guide-pwa-content/blob/master/languages.json). Each Language will then have a folder with all the pages as html-files and a `strings.json` for strings used inside the app: https://github.com/wc-guide/wc-guide-pwa-content/tree/master/lang/de

### Translations
Translations will be loaded only if needed: https://github.com/wc-guide/wc-guide-pwa/blob/master/src/app/i18n.js  
Therefore it will create a request for the needed language files as soon as the user changes the language.


