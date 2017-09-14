## Introduction

## SASS (SCSS)

* Used [libsass](http://sass-lang.com/libsass) C++ implementation is fast.  
  In the past has been used [terribly slow](https://www.devbridge.com/articles/increasing-sass-compiling-performance-or-when-every-second-counts)  
  Ruby implementation. Ruby is no longer needed.
* It's [faster](https://www.solitr.com/blog/2014/01/css-preprocessor-benchmark) than [Less](http://lesscss.org).
* [Sass vs Less](https://www.slant.co/versus/763/764/~less_vs_sass)

**Read more**
* [Bourbon] - a lightweight mixin library for Sass(http://bourbon.io) (or alternatively [Compass](http://compass-style.org)).

## 7-1 pattern

[7-1 pattern](https://sass-guidelin.es/#the-7-1-pattern)

## Gulp task

`compile-styles`

![output: gulp compile-styles](https://raw.githubusercontent.com/webrouse/n-sandbox/docs-images/gulp/compile-styles.png)

### Configuration

`browserslist` is also used by [babel-preset-env](https://github.com/babel/babel-preset-env) (see [Scripts](https://github.com/webrouse/n-sandbox/wiki/Scripts)). 

You can test which browsers match `browserslist` using [this page](http://browserl.ist/?q=%3E+1%25%2C+Last+3+versions%2C+IE+10). 

### Icon font styles