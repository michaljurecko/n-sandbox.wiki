* [Introduction](#introduction)
* [Gulp task](#gulp-task)
  * [Configuration](#configuration)
* [Browsersync UI](#browsersync-ui)
* [FAQ](#faq)

## Introduction

**[Browsersync](https://www.browsersync.io/) is very useful to synchronised manual testing in browsers.**

Scroll and click actions are mirrored between browsers on all devices.

Browsersync is also used to reload browsers on asset change / recompilation.

See more in [Browsersync demo video](https://www.youtube.com/watch?v=907K7nqYesg).

## Gulp task

Browsersync server starts with Gulp task `serve`.

![output: gulp serve](https://raw.githubusercontent.com/webrouse/n-sandbox/docs-images/gulp/serve.png)

Task includes [default](https://github.com/webrouse/n-sandbox/wiki/Gulp#gulp-or-gulp-default) and [watch](https://github.com/webrouse/n-sandbox/wiki/Gulp#gulp-watch) tasks.

**Browsersync proxy all request to [build-in PHP server](http://php.net/manual/en/features.commandline.webserver.php) (port `8000`).**

After running, Browsersync lists the application URLs: 
* on local machine, eg. `http://localhost:3000`
* on local network, eg. `http://192.168.1.12:3000`

On asset change, [gulp-watch](https://www.npmjs.com/package/gulp-watch) recompiles assets and Browsersync reloads browsers.

If an error occurs, you will be notified:
* in console
* in your desktop via [node-notifier](https://www.npmjs.com/package/node-notifier)
* in the browsers via [Browsersync](https://github.com/webrouse/n-sandbox/wiki/Browsersync)

### Configuration

* **browsersyncPort** *(number)*  
  Browsersync listen port.
* **browsersyncWatch** *(array)*  
  Files that change will cause reload of browsers connected via Browsersync.

## Browsersync UI

Browsersync UI is accessible on a port listed in console (usually `3002`).

It has many features: remote debug, network throttling, sync options, ...

![output: gulp serve](https://raw.githubusercontent.com/webrouse/n-sandbox/docs-images/gulp/browsersync-ui.png)

## FAQ

*No questions.*

If you have a question, suggestion or problem, create a [issue](https://github.com/webrouse/n-sandbox/issues).