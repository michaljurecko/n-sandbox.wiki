This tutorial is a **practical introduction** to working with this sandbox.

For a better understanding of a specific area, read pages [listed in the Home page](https://github.com/webrouse/n-sandbox/wiki).

**Content**
* [Create a new project](https://github.com/webrouse/n-sandbox/wiki/Tutorial#create-a-new-project)
* [Install dependencies](https://github.com/webrouse/n-sandbox/wiki/Tutorial#install-dependencies)
* [Start of development](https://github.com/webrouse/n-sandbox/wiki/Tutorial#start-of-development)

## Create a new project

**Create a new project using [composer](https://getcomposer.org/)**
```
composer create-project webrouse/n-sandbox path/to/install
cd path/to/install
```

You might be interested in [Directory structure](https://github.com/webrouse/n-sandbox/wiki/Directory-structure).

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

**Set project name, license, authors, ...**
* [composer.json](https://github.com/webrouse/n-sandbox/blob/master/composer.json)
* [package.json](https://github.com/webrouse/n-sandbox/blob/master/package.json)
* [app/config/extensions/monolog.neon](https://github.com/webrouse/n-sandbox/blob/master/app/config/extensions/monolog.neon) (for logs)

**Run development server with Gulp `serve` task**
```
gulp serve
```

The `serve` task
* compiles assets (it includes [default](https://github.com/webrouse/n-sandbox/wiki/Gulp#gulp-or-gulp-default) task)
* runs [PHP built-in server](http://php.net/manual/en/features.commandline.webserver.php) on `localhost:8000` 
* runs [Browsersync](https://github.com/webrouse/n-sandbox/wiki/Browsersync) server on `localhost:3000` (it proxy request to PHP server). 
* watches for changes and recompile assets + reload browsers

**Visit `http://localhost:3000/checker`**
* Check minimal requirements.
* If some issues, install the missing PHP extensions.

**Visit `http://localhost:3000` in your browser to see the welcome page.**

The `gulp serve` process needs to be restarted only if you modify [gulpfile.babel.js](https://github.com/webrouse/n-sandbox/blob/master/gulpfile.babel.js).

See all tasks in [Gulp: List of all project tasks](https://github.com/webrouse/n-sandbox/wiki/Gulp#list-of-all-project-tasks).

## Create a favicon

Modify [resources/graphic/favicon.svg](https://github.com/webrouse/n-sandbox/blob/master/resources/graphic/favicon.svg) in your favorite vector graphics editor.

Process `gulp serve` that runs you in the background will do all the work.
* It generates `ico` favicon in `www/favicon.icon` and `www/build/icons/favicon.xxxxxxxxxx.ico`.
* It generates `png` favicon in `www/build/icons/favicon.xxxxxxxxxx.png`.
* It generates `png` touch icon in `www/build/icons/apple.xxxxxxxxxx.png`.
* It also reloads your browsers to make changes visible.
* `xxxxxxxxxx` in filenames is content has for [Cache busting](https://github.com/webrouse/n-sandbox/wiki/Assets-cache-busting).


