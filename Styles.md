## Introduction

## SASS (SCSS)

* It's [faster](https://www.solitr.com/blog/2014/01/css-preprocessor-benchmark) than [Less](http://lesscss.org) with [libsass](http://sass-lang.com/libsass) C++ implementation. [Ruby](https://www.devbridge.com/articles/increasing-sass-compiling-performance-or-when-every-second-counts) is no longer needed.
* It has a [clear](https://www.linkedin.com/pulse/less-vs-sass-its-time-switch-alessio-pellegrini) `.scss` syntax based on CSS.

**Read more**
* [Example SCSS code](https://github.com/cakebaker/scss-syntax.vim/blob/master/example.scss).
* [SCSS playground](http://sassmeister.com).
* [Breakpoints-sass](https://www.npmjs.com/package/breakpoint-sass) (included in the project, see [_breakpoints.scss](https://github.com/webrouse/n-sandbox/blob/master/resources/styles/base/_breakpoints.scss))
* Mixins libraries: [Bourbon](http://bourbon.io) ([npm](https://www.npmjs.com/package/bourbon)), [Compass](http://compass-style.org) ([npm](https://www.npmjs.com/package/compass-mixins)).
* Grids libraries: [Neat](http://neat.bourbon.io/) ([npm](https://www.npmjs.com/package/node-neat#gulpjs-usage)), [Susy](http://oddbird.net/susy) ([npm](https://www.npmjs.com/package/susy))

## 7-1 pattern

[7-1 pattern](https://sass-guidelin.es/#the-7-1-pattern)

## Gulp task

`compile-styles`

![output: gulp compile-styles](https://raw.githubusercontent.com/webrouse/n-sandbox/docs-images/gulp/compile-styles.png)

### Configuration

`browserslist` is also used by [babel-preset-env](https://github.com/babel/babel-preset-env) (see [Scripts](https://github.com/webrouse/n-sandbox/wiki/Scripts)). 

You can test which browsers match `browserslist` using [this page](http://browserl.ist/?q=%3E+1%25%2C+Last+3+versions%2C+IE+10). 

### Icon font styles