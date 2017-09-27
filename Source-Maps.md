## Introduction

[Source map](https://developer.mozilla.org/en-US/docs/Tools/Debugger/How_to/Use_a_source_map) is file (or part of compiled file) used to map compiled code back to source code. 

It's used to debug JS and CSS code in browsers.

Browsers use the compiled code, but the developer sees and debugs the source code.

**In this project are source maps generated for all scripts and styles using [gulp-sourcemaps](https://www.npmjs.com/package/gulp-sourcemaps).**

Source maps are disabled in `--production` mode to keep your source codes secret.

## Usage in browsers

Source-mapping in the browsers is enabled by default (check for sure).

Sometimes it's needed to reload the page after opening the debugger.

### Debug source SCSS rules

![sourcemap SCSS](https://raw.githubusercontent.com/webrouse/n-sandbox/docs-images/gulp/sourcemap-scss.png)

### Debug source JavaScript (ES6+)

![sourcemap JS](https://raw.githubusercontent.com/webrouse/n-sandbox/docs-images/gulp/sourcemap-js.png)

### Set breakpoints in the source code

![sourcemap JS](https://raw.githubusercontent.com/webrouse/n-sandbox/docs-images/gulp/sourcemap-js2.png)

