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
* Asynchronous [Node.js streams](https://www.sitepoint.com/basics-node-js-streams) are used to speed up builds.
* Streams are initially [hard to understand](https://github.com/substack/stream-handbook), but you can teach a new useful practices.
* The code is good readable and you can make adjustments without deep understanding of the used plugins.
* It is available a large number of [plugins](https://gulpjs.com/plugins).
* If you need something special, it's easy to create a custom plugin using [through2](https://gulpjs.org/writing-a-plugin).

**Read more**
* [Gulp API](https://github.com/gulpjs/gulp/blob/master/docs/API.md)
* [Gulp for beginners](https://css-tricks.com/gulp-for-beginners/)
* [Comparison of build tools](https://da-14.com/blog/gulp-vs-grunt-vs-webpack-comparison-build-tools-task-runners)

### Why Node.js tools?


## Project tasks

### Coding standards

#### lint

#### lint-php

#### lint-scripts

#### lint-styles

### Tests

#### test

### Assets compilation

#### compile-scripts

#### scripts

#### compile-styles

#### styles

#### favicon

### Git hooks

#### pre-push

### Common

#### default

#### watch

#### clean

### Server tasks

#### serve-php

#### serve

## Configuration

## Functions

## Suggestions for other tasks

### Deploy

### Tests