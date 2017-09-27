## Introduction

[Source map](https://developer.mozilla.org/en-US/docs/Tools/Debugger/How_to/Use_a_source_map) is file (or part of compiled file) used to map compiled code back to source code. 

It's used to debug JS and CSS code in browsers.

Browser uses the compiled code, but the developer sees and debugs the source code.

**Source maps are generated for all scripts and styles using [gulp-sourcemaps](https://www.npmjs.com/package/gulp-sourcemaps).**

Source maps are disabled in `--production` mode to keep your source codes secret.

![sourcemaps SCSS](https://raw.githubusercontent.com/webrouse/n-sandbox/docs-images/gulp/sourcemaps-scss.png)

![sourcemaps JS](https://raw.githubusercontent.com/webrouse/n-sandbox/docs-images/gulp/sourcemaps-js.png)

![sourcemaps JS](https://raw.githubusercontent.com/webrouse/n-sandbox/docs-images/gulp/sourcemaps-js2.png)

