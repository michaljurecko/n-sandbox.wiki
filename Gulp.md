* [Introduction](#introduction)
* [Project tasks](#project-tasks)
  * [Coding standards](#coding-standards)
  * [Tests](#tests)
  * [Assets compilation](#project-tasks)
  * [Git hooks](#git-hooks)
  * [Common](#common)
  * [Server tasks](#server-tasks)
* [Configuration](#configuration)
* [Functions](#functions)
* [Suggestions for other tasks](#suggestions-for-other-tasks)

## Introduction

[Gulp](https://gulpjs.com) is tasks runner written in [Node.js](https://nodejs.org/en). 

**Key features**
* Tasks are defined in `gulpfile.babel.js` ([see in the project](https://github.com/webrouse/n-sandbox/blob/master/gulpfile.babel.js))  
or in `gulpfile.js` when the ES6 syntax is not used.
* [Code over configuration](https://stackoverflow.com/questions/39200309/what-is-code-over-configuration) approach is flexible for complex tasks.
* Asynchronous [Node.js streams](https://www.sitepoint.com/basics-node-js-streams) bring high speed of build, but initially are [hard to understand](https://github.com/substack/stream-handbook).
* The code is good readable and you can make adjustments without deep understanding.
* A large number of [plugins](https://gulpjs.com/plugins).
* If you need something special, it's easy to create a custom plugin using [through2](https://gulpjs.org/writing-a-plugin).

**Read more**
* [Gulp API](https://github.com/gulpjs/gulp/blob/master/docs/API.md)
* [Gulp for beginners](https://css-tricks.com/gulp-for-beginners/)
* [Comparison of build tools](https://da-14.com/blog/gulp-vs-grunt-vs-webpack-comparison-build-tools-task-runners)
* [NPMCompare: webpack,broccoli,grunt,gulp](https://npmcompare.com/compare/webpack,broccoli,grunt,gulp)

### Why Node.js tools?

Can you ask, is not enough PHP tools?

There are some PHP tools:
* [Phing](https://www.phing.info) tasks runner
* [Robo](http://robo.li) tasks runner
* [WebLoader](https://github.com/janmarek/WebLoader)
* [Assetic](https://github.com/kriswallsmith/assetic)

**Reasons, why not to use them**
* Using Node.js in the background cannot be often avoided.  
  They are unnecessary extra layer.
* They are slower.
* They are great for simple use, but they are failing in complex tasks.
* They are less used and developed.

**Read more**
* [Why I Switched from Assetic to Gulp](https://knpuniversity.com/blog/gulp-assetic)
* [What use for assets in Symfony?](https://stackoverflow.com/a/36167113/8077303)

## Project tasks

All tasks are defined in [gulpfile.babel.js](https://github.com/webrouse/n-sandbox/blob/master/gulpfile.babel.js).

Here is their brief description with example output.

### Coding standards

#### lint

#### lint-php

![output: gulp lint-php](https://raw.githubusercontent.com/webrouse/n-sandbox/docs-images/gulp/lint-php.png)

![output: gulp lint-php --fix](https://raw.githubusercontent.com/webrouse/n-sandbox/docs-images/gulp/lint-php-fix.png)

#### lint-scripts

![output: gulp lint-scripts](https://raw.githubusercontent.com/webrouse/n-sandbox/docs-images/gulp/lint-scripts.png)

![output: gulp lint-scripts --fix](https://raw.githubusercontent.com/webrouse/n-sandbox/docs-images/gulp/lint-scripts-fix.png)

#### lint-styles

![output: gulp lint-styles](https://raw.githubusercontent.com/webrouse/n-sandbox/docs-images/gulp/lint-styles.png)

[not support --fix flag](https://github.com/sasstools/sass-lint/pull/1089)

### Tests

#### test

![output: gulp test](https://raw.githubusercontent.com/webrouse/n-sandbox/docs-images/gulp/test.png)

### Assets compilation

#### compile-scripts

![output: gulp compile-scripts](https://raw.githubusercontent.com/webrouse/n-sandbox/docs-images/gulp/compile-scripts.png)

#### scripts

#### compile-styles

![output: gulp compile-styles](https://raw.githubusercontent.com/webrouse/n-sandbox/docs-images/gulp/compile-styles.png)

#### styles

#### favicon

![output: gulp favicon](https://raw.githubusercontent.com/webrouse/n-sandbox/docs-images/gulp/favicon.png)

### Git hooks

#### pre-commit

![output: gulp pre-commit](https://raw.githubusercontent.com/webrouse/n-sandbox/docs-images/gulp/pre-commit.png)

### Common

#### default

#### watch

#### clean

### Server tasks

#### serve-php

#### serve

![output: gulp serve](https://raw.githubusercontent.com/webrouse/n-sandbox/docs-images/gulp/serve.png)

## Configuration

## Functions

## Suggestions for other tasks

### Deploy

### Tests