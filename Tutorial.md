This tutorial is a **practical introduction** to working with this sandbox.

For a better understanding of a specific area, read pages [listed in the Home page](https://github.com/webrouse/n-sandbox/wiki).

## Create a new project

**Create a new project using [composer](https://getcomposer.org/)**
```
composer create-project webrouse/n-sandbox path/to/install
cd path/to/install
```

## Install dependencies

**Install the `gulp` command**
```
sudo npm install --global gulp-cli
```

**Install JavaScript dependencies using [npm](https://www.npmjs.com/get-npm)**
```
npm install
```

## Start of development

**Run `serve` task using `gulp` and profit**
```
gulp serve
```

*Visit `http://localhost:3000/checker` to check minimal requirements, if some issues, install the missing extensions.*

*Visit `http://localhost:3000` in your browser to see the welcome page.*

The `serve` task:
 * includes `default` and `watch` tasks
 * checks coding standards for `php`, `js` and `scss` files
 * compiles `js`, `scss` files and other assets
 * runs the [PHP built-in webserver](http://php.net/manual/en/features.commandline.webserver.php) on `localhost:8000` using project [php.ini](https://github.com/webrouse/n-sandbox/blob/master/php.ini)
 * runs [Browsersync](https://www.browsersync.io) server on `localhost:3000` that proxy requests to the PHP server
 * watches for changes and then check + recompile assets


You can append`--silent` to suppress unnecessary output
```
gulp serve --silent
```

You can append `--fix` flag to automatically fix coding standards issues:
```
gulp --fix
gulp lint --fix
gulp serve --fix
```

To one-shot assets check and compilation run the `default` task:
```
gulp
```