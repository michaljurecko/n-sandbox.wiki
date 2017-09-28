## Introduction

[Browsersync](https://www.browsersync.io/) is useful to synchronised manual browser testing.

Scroll and click actions are mirrored between browsers on all devices.

Browsersync is used also to reload browsers on asset change.

## Gulp task

Browsersync server starts with Gulp task `serve`.

![output: gulp serve](https://raw.githubusercontent.com/webrouse/n-sandbox/docs-images/gulp/serve.png)

Task includes [default](https://github.com/webrouse/n-sandbox/wiki/Gulp#gulp-or-gulp-default) and [watch](https://github.com/webrouse/n-sandbox/wiki/Gulp#gulp-watch) tasks.

After start, task lists application url (port `3000`) and url for Browsersync UI (port `3002`).

Browsersync server is available on `localhost` and on the local network.

## Browsersync UI

Browsersync UI is accessible on a port listed in console (usually `3002`).

It has many features: remote debug, network throttling, sync options, ...

![output: gulp serve](https://raw.githubusercontent.com/webrouse/n-sandbox/docs-images/gulp/browsersync-ui.png)