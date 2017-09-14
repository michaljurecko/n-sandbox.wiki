* [Introduction](#introduction)
* [ES6+ standards](#es6-standards)
* [Babel](#babel)
  * [Env preset](#env-preset)
* [Rollup](#rollup)
  * [Rollup & node modules](#rollup--node-modules)
* [Gulp task](#gulp-task)
  * [Configuration](#configuration)
* [Locales extraction](#locales-extraction)
  * [Configuration](#configuration-1)
  * [Example](#example)

## Introduction
[ECMAScript](https://stackoverflow.com/questions/4269150/what-is-ecmascript) (ES) is JavaScript standard followed by [implementations](https://en.wikipedia.org/wiki/List_of_ECMAScript_engines) in specific browsers. 

The support of the [ECMAScript](https://en.wikipedia.org/wiki/ECMAScript) features is [different among browsers](https://kangax.github.io/compat-table/es6).  
Writing JavaScript in the older, [widely supported](http://caniuse.com/#search=es5) `ES5` (or `ES3`) standard is [unpleasant](https://medium.com/front-end-hacking/es6-vs-es5-9254f8390332).  
`ES6+` brings [great features](https://webapplog.com/es6/) but it's [not yet well supported](http://kangax.github.io/compat-table/es6) in browsers.

**One solution is to use [a language that compiles into JavaScript](https://github.com/jashkenas/coffeescript/wiki/list-of-languages-that-compile-to-js).**  
This solution is less used. Reason is that the `ES6+` standards have [richer features](https://robots.thoughtbot.com/replace-coffeescript-with-es6).  
In addition, these languages are not standardized, new syntax must be learned,  
and it's not guaranteed their long-term existence.

The exception is [TypeScript](https://www.typescriptlang.org), which includes ECMAScript features and adds static typing.

**The best solution is to write scripts in the latest stable ECMAScript standard**   
and  [transpile](https://en.wikipedia.org/wiki/Source-to-source_compiler) them into older standard according to the current browsers compatibility.

This is exactly what happens in this project using the tools described on this page.

## ES6+ standards

[ECMAScript 6](https://en.wikipedia.org/wiki/ECMAScript#6th_Edition_-_ECMAScript_2015) was finalized in June 2015. It adds significant new syntax to JavaScript including classes and modules. Browser support is incomplete and therefore is code transpiled into older [ECMAScript 5](https://en.wikipedia.org/wiki/ECMAScript#5th_Edition)  using [Babel](#babel).

**Read more**
* [History of ECMAScript](http://www.benmvp.com/learning-es6-history-of-ecmascript)
* [ES6 (2015) features](http://es6-features.org) - many significant changes over ES5, classes, ...
* [ES7 (2016) features](http://2ality.com/2016/01/ecmascript-2016.html) - exponentiation operator, ...
* [ES8 (2017) features](https://hackernoon.com/es8-was-released-and-here-are-its-main-new-features-ee9c394adf66) - async functions, ...

## Babel

[Babel](http://babeljs.io) is compiler of ES6+ code to older versions.  
Support for [language features](https://babeljs.io/learn-es2015/) is provided by [plugins](https://babeljs.io/docs/plugins) and their [presets](https://babeljs.io/docs/plugins/#presets).

In this project, Babel is not used directly but via [rollup-plugin-babel](https://www.npmjs.com/package/rollup-plugin-babel) (see [Rollup](#rollup)).

Babel presets are defined in [package.json](https://github.com/webrouse/n-sandbox/blob/master/package.json) in `babel.presets` key. 

Usually, only the `env` preset is needed.

### Env preset

Babel [preset-env](https://babeljs.io/docs/plugins/preset-env) automatically determines which plugins are required by [target browsers](https://github.com/babel/babel-preset-env#targets).

Selection of plugins is based on the list of the supported browsers  
defined in [package.json](https://github.com/webrouse/n-sandbox/blob/master/package.json) using [browserslist](https://github.com/ai/browserslist) library.

Important lines from [package.json](https://github.com/webrouse/n-sandbox/blob/master/package.json):
```json
{
  "babel": {
    "presets": [
      "env"
    ]
  },
  "browserslist": [
    "> 1%",
    "Last 3 versions",
    "IE 10"
  ]
}
```

`browserslist` is also used by [CSS autoprefixer](https://github.com/postcss/autoprefixer), see [Styles](https://github.com/webrouse/n-sandbox/wiki/Styles). 

You can test which browsers match `browserslist` using [this page](http://browserl.ist/?q=%3E+1%25%2C+Last+3+versions%2C+IE+10). 

#### How it works?

Based on the `browserslist` is generated a list of plugins for missing browsers features.

Eg. `IE 8, Chrome 55` includes all plugins required by `IE 8` since you want to support both.

#### Polyfills

Env preset can automatically include required [polyfills](https://en.wikipedia.org/wiki/Polyfill) using [usebuiltins](https://github.com/babel/babel-preset-env#usebuiltins) option (default `false`).

**Polyfills are included regardless of whether or not they are used in the project.**  
It unnecessarily increases file size.

For this reason, don't use [usebuiltins](https://github.com/babel/babel-preset-env#usebuiltins) option  
and manually import required polyfills from [core-js](https://www.npmjs.com/package/core-js) in [resources/scripts/polyfills.js](https://github.com/webrouse/n-sandbox/blob/master/resources/scripts/polyfills.js).

Alternatively, you can use [polyfill.io](https://polyfill.io/v2/docs/) which generates polyfills based on the `User-Agent` header.

## Rollup

[Rollup](https://github.com/rollup/rollup) is module bundler for JavaScript:
* It compiles modules (smaller separated pieces of code) into one application.
* Can process modules of [different formats](https://davidbcalhoun.com/2014/what-is-amd-commonjs-and-umd/).
* Module is included using [import](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/import) keyword (or using [require](https://medium.freecodecamp.org/requiring-modules-in-node-js-everything-you-need-to-know-e7fbd119be8), if Babel is not used).

In practice, this means that you can import any custom module, class or NodeJs library 
and the Rollup will take care of everything else.

**Example: import `Application` class**
```js
// FILE: app/Application.js
export default class Application {
  run() {
    // ...
  }
}
```

```js
// FILE: main.js
import Application from './app/Application';

const app = new Application();
app.run();
```

### Rollup & node modules

Rollup also allows direct import of the installed package (from `node_modules`).

```js
import underscore from 'underscore';

console.log(underscore.last([1, 2, 3]));
```

It is usually better to use the `es` version of the library, eg. [underscore-es](https://www.npmjs.com/package/underscore-es).

Then it's easy to import only one function without unnecessary parts.

```js
import _last from 'underscore-es/last';

console.log(_last([1, 2, 3]));
```

**But there can be different problems.**

The library may not be properly implemented (see [Rollup Troubleshooting](https://github.com/rollup/rollup/wiki/Troubleshooting)).

For this reason, it is easier to include the library "as is"  
before application scripts, eg. content of `node_modules/underscore/underscore.min.js`.

It's simple with [compile-scripts](#configuration) task.  
Libraries from `libs` key are added before Rollup output.

It allows you to use the library globally. You can add `/* global NAME */` comment for [eslint](https://github.com/webrouse/n-sandbox/wiki/Scripts-coding-standards).

```js
// content of underscore.min.js added with compile-scripts task

/* global _ */

console.log(_.last([1, 2, 3]));
```

**Choose the method that you prefer.** You can also combine them. Both have their pros and cons.

## Gulp task

Gulp task `compile-scripts` compiles scripts according configuration.

It is included in the `scripts` task, which also checks [scripts codding standards](https://github.com/webrouse/n-sandbox/wiki/Scripts-coding-standards).

![output: gulp compile-scripts](https://raw.githubusercontent.com/webrouse/n-sandbox/docs-images/gulp/compile-scripts.png)

For compilation of optimized scripts for production use `--production` flag.

### Configuration

For more information, see [Gulp/Configuration](https://github.com/webrouse/n-sandbox/wiki/Gulp#configuration).

* **compressJs** *(boolean)*  
Compress output JavaScript? See <a href="https://github.com/mishoo/UglifyJS2#api-reference">uglify.compress</a> option. Global option, can be overridden.
* **mangleJs** *(boolean)*  
Mangle output JavaScript? See <a href="https://github.com/mishoo/UglifyJS2#api-reference">uglify.mangle</a> option. Global option, can be overridden.
* **scripts** *(object)*  
Definition of scripts for compilation.
  * **key** *(string)*  
    Output file.
  * **value** *(object)*  
    Options. At least *libs* or *entrypoint* must be defined.
    * **compress** *(boolean)*   
       Compress output? Overrides global *compressJs*.
    * **mangle** *(boolean)*  
       Mangle output? Overrides global *mangleJs*.
    * **libs** *(array)*  
        Libraries inserted at the output beginning (path or stream factory).
    * **entrypoint** *(string)*  
        Path to Rollup entrypoint script.

> **Note**: *libs* output is added before *entrypoint* output if both are used.

#### Example

```js
const production = !!util.env.production;

const config = {
  compressJs: production,
  mangleJs: production,
  // ...
  scripts: {
    // Example A: merge vendor libs
    'js/A.js': {
      compress: false, // eg. scripts are already minified
      libs: [
        () => gulp.src(...).pipe(...), // stream factory
        './node_modules/underscore/underscore.min.js',
      ],
    },

    // Example B: compile app script with Rollup
    'js/B.js': {
      mangle: false, // disable mangle, if scripts depends on names
      entrypoint: 'resources/scripts/bootstrap.js',
    },

    // Example C: merge vendor libs AND compile app script with Rollup
    'js/C.js': {
      libs: [
        () => gulp.src(...).pipe(...), // stream factory
        './node_modules/underscore/underscore.min.js',
      ],
      entrypoint: 'resources/scripts/bootstrap.js',
    },
  },
  // ...
}
```

Generated file `www/build/js/A.2f2e02028d.js` contains:
1. content of the stream
2. content of `node_modules/underscore/underscore.min.js`

Generated file `www/build/js/B.5a2cc80b49.js` contains:
1. output of `resources/scripts/bootstrap.js` compiled with Rollup

Generated file `www/build/js/C.e5857826b1.js` contains:
1. content of the stream
2. content of `node_modules/underscore/underscore.min.js`
3. output of `resources/scripts/bootstrap.js` compiled with Rollup

## Locales extraction

Task `compile-scripts` extracts used translation messages from scripts compiled with Rollup.

List of used messages and locales (in `neon` format) are then transformed to JavaScript locales.

**Translator calls are searched only in the Rollup output, not in the `libs`.**

On client side is used [BazingaTranslator](https://github.com/willdurand/BazingaJsTranslationBundle/blob/master/Resources/js/translator.js) that is compatible with [Kdyby/Translation](https://github.com/Kdyby/Translation).

**For more information, see:**
* `LocalizationPlugin` in [gulpfile.babel.js](https://github.com/webrouse/n-sandbox/blob/master/gulpfile.babel.js)
* page [Translations (server and client side)](https://github.com/webrouse/n-sandbox/wiki/Translations-(server-and-client-side))

### Configuration

* **localeGlobs** *(string or array)*  
Location of locales in `neon` format for each language.  
Default `resources/locales/*/*.*.neon`.

* **localeOutput** *(string)*  
Output for JavaScript locales.  
Default `js/locales/*`.

* **translatorVars** *(string)*  
Allowed names of translator variables for message extraction.  
Default `['translator', 't']`.

### Example

Locale, `locales/en/messages.en.neon`:
```yaml
app:
    started: Application successfully launched.
hello: Hello %name%
applesCount: There is one apple|There are %count% apples
serverSide: This message is used only on the server side.
```

Script, `resources/scripts/bootstrap.js`:
```js
/* global Translator */

console.log(Translator.trans('app.started'));
console.log(Translator.trans('hello', { name: "John" }));
console.log(Translator.transChoice('applesCount', 1));
console.log(Translator.transChoice('applesCount', 10));
```

Generated JavaScript locale, `www/build/js/locales/en.624a3ae1f2.js`:
```js
Translator.fromJSON({
  "locale": "en",
  "translations": {
    "en": {
      "messages": {
        "app.started": "Application successfully launched.",
        "hello": "Hello %name%",
        "applesCount": "There is one apple|There are %count% apples"
      }
    }
  }
});
```

Browser output:
```
Application successfully launched.
Hello John
There is one apple
There are 10 apples
```