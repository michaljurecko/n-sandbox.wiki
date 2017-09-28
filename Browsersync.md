## Introduction

[Browsersync](https://www.browsersync.io/) is useful to synchronised manual browser testing.

Scroll and click actions are mirrored between browsers on all devices.

Browsersync is used also to reload browsers on asset change.

## Gulp task

Browsersync server starts with Gulp task `serve`.

![output: gulp serve](https://raw.githubusercontent.com/webrouse/n-sandbox/docs-images/gulp/serve.png)

Task includes [default](https://github.com/webrouse/n-sandbox/wiki/Gulp#gulp-or-gulp-default) and [watch](https://github.com/webrouse/n-sandbox/wiki/Gulp#gulp-watch) tasks.

After running, Browsersync lists the application URLs: 
* on local machine, eg. `http://localhost:3000`
* on the local network, eg. `http://192.168.1.12:3000`

## Browsersync UI

Browsersync UI is accessible on a port listed in console (usually `3002`).

It has many features: remote debug, network throttling, sync options, ...

![output: gulp serve](https://raw.githubusercontent.com/webrouse/n-sandbox/docs-images/gulp/browsersync-ui.png)