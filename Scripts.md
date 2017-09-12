## Introduction

The JavaScript world can by a little [complicated](https://hackernoon.com/how-it-feels-to-learn-javascript-in-2016-d3a717dd577f).  
The presence of the [ECMAScript](https://en.wikipedia.org/wiki/ECMAScript) features is [different among browsers](https://kangax.github.io/compat-table/es6).  
Writing JavaScript in the older, widely supported `ES5` standard is [unpleasant](https://medium.com/front-end-hacking/es6-vs-es5-9254f8390332).  
`ES6` (or `ES2015`) brings [great features](https://webapplog.com/es6/) but it's [not yet well supported](http://kangax.github.io/compat-table/es6) in browsers.

A similar problem will continue in the future. Always it will take quite a while until the majority of users use a compatible browser. But new features can be very useful. What to do?

**One solution is not to use JavaScript**, but [a language that compiles into JavaScript](https://github.com/jashkenas/coffeescript/wiki/list-of-languages-that-compile-to-js).  
This solution is less used. Reason is that the `ES6+` standards have [richer features](https://robots.thoughtbot.com/replace-coffeescript-with-es6).  
In addition, these languages are not standardized, new syntax must be learned, and it's not guaranteed their long-term existence.

The exception is [TypeScript](https://www.typescriptlang.org), which includes ECMAScript features and adds static typing.

**The best solution is to write scripts in the latest stable ECMAScript standard** (`ES2017`)  
and compile them into older standard (`ES5`) according to the current browsers compatibility.

This is exactly what happens in this project using the tools described on this page.

## ES6+ standards

**Read more**
* [History of ECMAScript](http://www.benmvp.com/learning-es6-history-of-ecmascript)
* [ES6 (2015) features](http://es6-features.org) - many significant changes over ES5, classes, ...
* [ES7 (2016) features](http://2ality.com/2016/01/ecmascript-2016.html) - exponentiation operator, ...
* [ES8 (2017) features](https://hackernoon.com/es8-was-released-and-here-are-its-main-new-features-ee9c394adf66) - async functions, ...

## Babel

### babel-preset-env

## Rollup

## Gulp task - `compile-scripts` 

### Configuration

### Merge vendor scripts

### Rollup application scripts

### Locales extraction