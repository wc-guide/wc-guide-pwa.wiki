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
