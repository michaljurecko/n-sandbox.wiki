* [Introduction](#introduction)
* [Usage in browsers](#usage-in-browsers)
  * [SCSS styles](#scss-styles)
  * [Next-generation JavaScript (ES6+)](#next-generation-javascript-es6)
  * [Breakpoints in the original source code](#breakpoints-in-the-original-source-code)
* [FAQ](#faq)

## Introduction

[Source map](https://developer.mozilla.org/en-US/docs/Tools/Debugger/How_to/Use_a_source_map) is file (or part of compiled file) used to map compiled code back to source code. 

It's used to debug JS and CSS code in browsers.

Browsers use the compiled code, but developers see and debug the source code.

**In this project are source maps generated using [gulp-sourcemaps](https://www.npmjs.com/package/gulp-sourcemaps).**

Source maps are disabled in `--production` mode to keep your source codes secret.

## Usage in browsers

Source-mapping is in the browsers enabled by default (check for sure).

Sometimes you need to reload the page after opening the debugger.

### SCSS styles

![sourcemap SCSS](https://raw.githubusercontent.com/webrouse/n-sandbox/docs-images/gulp/sourcemap-scss.png)

### Next-generation JavaScript (ES6+)

![sourcemap JS](https://raw.githubusercontent.com/webrouse/n-sandbox/docs-images/gulp/sourcemap-js.png)

### Breakpoints in the original source code

![sourcemap JS](https://raw.githubusercontent.com/webrouse/n-sandbox/docs-images/gulp/sourcemap-js2.png)

## FAQ

*No questions.*

If you have a question, suggestion or problem, create a [issue](https://github.com/webrouse/n-sandbox/issues).