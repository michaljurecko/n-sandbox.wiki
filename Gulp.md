* [Introduction](#introduction)
* [Usage in the project](#usage-in-the-project)
* [List of all project tasks](#list-of-all-project-tasks)
  * [Coding standards](#coding-standards)
  * [Tests](#tests)
  * [Assets compilation](#assets-compilation)
  * [Git hooks](#git-hooks)
  * [Common](#common)
  * [Server tasks](#server-tasks)
* [Configuration](#configuration)
* [Functions](#functions)
* [Suggestions for other tasks](#suggestions-for-other-tasks)
* [FAQ](#faq)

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
* [NPMCompare: webpack, broccoli, grunt, gulp](https://npmcompare.com/compare/webpack,broccoli,grunt,gulp)
* [Linux bash on Windows](https://www.howtogeek.com/265900/everything-you-can-do-with-windows-10s-new-bash-shell)

### Why Node.js tools?

Can you ask, is not enough PHP tools?

**There are some PHP tools**
* [Phing](https://www.phing.info) tasks runner
* [Robo](http://robo.li) tasks runner
* [WebLoader](https://github.com/janmarek/WebLoader)
* [Assetic](https://github.com/kriswallsmith/assetic)

**Why not to use PHP tools?**
* Using Node.js in the background cannot be often avoided.  
  They are unnecessary extra layer.
* They are slower.
* They are great for simple use, but they are failing in complex tasks.
* They are less used and developed.

**Read more**
* [Why I Switched from Assetic to Gulp](https://knpuniversity.com/blog/gulp-assetic)
* [What use for assets in Symfony?](https://stackoverflow.com/a/36167113/8077303)

## Usage in the project

**All you need to do while developing is to run `gulp serve`.**

Optionally, you can add the `--fix` flag to automatically fix coding standard issues.

After running, [Browsersync](https://github.com/webrouse/n-sandbox/wiki/Browsersync) lists the application URLs: 
* on local machine, eg. `http://localhost:3000`
* on local network, eg. `http://192.168.1.12:3000`

![output: gulp serve](https://raw.githubusercontent.com/webrouse/n-sandbox/docs-images/gulp/serve.png)

**Then visit the URL in your browsers on local machine and other devices (or simulators).**

![Browsersync GIF](https://raw.githubusercontent.com/webrouse/n-sandbox/docs-images/browsersync.gif)

On asset change, [gulp-watch](https://www.npmjs.com/package/gulp-watch) recompiles assets and [Browsersync](https://github.com/webrouse/n-sandbox/wiki/Browsersync) reloads browsers.

If an error occurs, you will be notified:
* in console
* in your desktop via [node-notifier](https://www.npmjs.com/package/node-notifier)
* in the browsers via [Browsersync](https://github.com/webrouse/n-sandbox/wiki/Browsersync)

### Production mode

If you want to compile optimized assets for production, run `gulp --production`.

## List of all project tasks

All tasks are defined in [gulpfile.babel.js](https://github.com/webrouse/n-sandbox/blob/master/gulpfile.babel.js) and imported files `build/gulp/tasks/*.js`.

Here is their brief description with example output.

### Coding standards

#### `gulp lint`

The task runs all linters: `lint-php`, `lint-scripts`, `lint-styles`.

#### `gulp lint-php`

The task `lint-php` runs the tasks `ecs` and `phpstan` sequentially.

#### `gulp ecs`

The task checks PHP coding standards using [easy-coding-standard](https://packagist.org/packages/symplify/easy-coding-standard) - [read more](https://github.com/webrouse/n-sandbox/wiki/PHP-coding-standards).

![output: gulp ecs](https://raw.githubusercontent.com/webrouse/n-sandbox/docs-images/gulp/ecs.png)

Append `--fix` flag to automatically fix issues.

![output: gulp ecs --fix](https://raw.githubusercontent.com/webrouse/n-sandbox/docs-images/gulp/ecs-fix.png)

#### `gulp phpstan`

The task checks PHP code using [phpstan](https://packagist.org/packages/phpstan/phpstan) - [read more](https://github.com/webrouse/n-sandbox/wiki/PHP-coding-standards).

![output: gulp phpstan](https://raw.githubusercontent.com/webrouse/n-sandbox/docs-images/gulp/phpstan.png)

#### `gulp lint-scripts`

The task checks scripts coding standards - [read more](https://github.com/webrouse/n-sandbox/wiki/Scripts-coding-standards).

![output: gulp lint-scripts](https://raw.githubusercontent.com/webrouse/n-sandbox/docs-images/gulp/lint-scripts.png)

Append `--fix` flag  to automatically fix issues.

![output: gulp lint-scripts --fix](https://raw.githubusercontent.com/webrouse/n-sandbox/docs-images/gulp/lint-scripts-fix.png)

#### `gulp lint-styles`

The task checks styles coding standards - [read more](https://github.com/webrouse/n-sandbox/wiki/Styles-coding-standards).

![output: gulp lint-styles](https://raw.githubusercontent.com/webrouse/n-sandbox/docs-images/gulp/lint-styles.png)

Sass-lint currently [not support --fix flag](https://github.com/sasstools/sass-lint/pull/1089). This feature should be supported shortly.

### Tests

#### `gulp test`

The task runs [Nette Tester](https://github.com/nette/tester).

![output: gulp test](https://raw.githubusercontent.com/webrouse/n-sandbox/docs-images/gulp/test.png)

### Assets compilation

#### `gulp compile-scripts`

The task compiles and merges vendor and application scripts - [read more](https://github.com/webrouse/n-sandbox/wiki/Scripts).

![output: gulp compile-scripts](https://raw.githubusercontent.com/webrouse/n-sandbox/docs-images/gulp/compile-scripts.png)

#### `gulp scripts`

The task runs `lint-scripts` and `compile-scripts`.

#### `gulp compile-styles`

The task compiles SCSS styles - [read more](https://github.com/webrouse/n-sandbox/wiki/Styles).

![output: gulp compile-styles](https://raw.githubusercontent.com/webrouse/n-sandbox/docs-images/gulp/compile-styles.png)

#### `gulp styles`

The task runs `lint-styles` and `compile-styles`.

#### `gulp icons`

The task compiles SVG icons to one file using [symbols](https://github.com/webrouse/n-sandbox/wiki/Icons#svg-symbols) - [read more](https://github.com/webrouse/n-sandbox/wiki/Icons#gulp-task-svg-compilation).

![output: gulp compile-icons](https://raw.githubusercontent.com/webrouse/n-sandbox/docs-images/gulp/icons.png)

#### `gulp favicon`

The task generates favicons and touch icon - [read more](https://github.com/webrouse/n-sandbox/wiki/Favicon-and-touch-icons).

![output: gulp favicon](https://raw.githubusercontent.com/webrouse/n-sandbox/docs-images/gulp/favicon.png)

### Common

#### `gulp` or `gulp default`

The task lints and compiles all assets.

It includes `clean`, `lint-php`, `scripts`, `styles` and `favicon`.

#### `gulp watch`

The task runs `default` task and watches for changes and then check and recompile assets.

#### `gulp clean`

The task removes all compiled assets.

### Server tasks

#### `gulp serve-php`

The task works the same way as `watch`, but also runs [build-in PHP server](http://php.net/manual/en/features.commandline.webserver.php) (default port is `8000`).

#### `gulp serve`

The task works the same way as `serve-php`, but also runs [Browsersync](https://www.browsersync.io/) (default port is `3000`).

![output: gulp serve](https://raw.githubusercontent.com/webrouse/n-sandbox/docs-images/gulp/serve.png)

### Git hooks

#### pre-commit

The task is [automatically run](https://www.npmjs.com/package/husky) with `git commit` (it's configured in [package.json](https://github.com/webrouse/n-sandbox/blob/master/package.json)).

It includes `lint` and `test` tasks.

![output: gulp pre-commit](https://raw.githubusercontent.com/webrouse/n-sandbox/docs-images/gulp/pre-commit.png)

To skip these checks, use: `git commit --no-verify`

## Configuration

At the beginning of the [gulpfile.babel.js](https://github.com/webrouse/n-sandbox/blob/master/gulpfile.babel.js) is configuration that allows you to make some changes without modifing the code.

<dl>
  <dt>publicDir</dt>
  <dd>Root of web accessible directories.</dd>

  <dt>buildDir</dt>
  <dd>
     A directory in the <b><i>publicDir</i></b> that is the root for all generated assets.<br>
     All other output paths are relative to this directory.
  </dd>

  <dt>manifest</dt>
  <dd>
      Target path of generated revision manifest.<br>
      Manifest contains paths (with hash for <a href="https://www.keycdn.com/support/what-is-cache-busting">cache busting</a>) of generated assets.
  </dd>

  <dt>fix</dt>
  <dd>Boolean. Fix fixable issues in coding standards checks?</dd>

  <dt>compressJs</dt>
  <dd>Boolean. Compress scripts with <a href="https://github.com/mishoo/UglifyJS2#api-reference">Uglify</a>? Global option, can be overridden, see <i>scripts</i>.</dd>

  <dt>mangleJs</dt>
  <dd>Boolean. Mangle scripts (<a href="https://github.com/mishoo/UglifyJS2#api-reference">Uglify.mangle</a>)? Global option, can be overridden, see <i>scripts</i>.</dd>

  <dt>compressCss</dt>
  <dd>Boolean. Compress CSS with <a href="https://www.npmjs.com/package/cssnano">Cssnano</a>? Global option, can be overridden, see <i>styles</i>.</dd>

  <dt>sourcemaps</dt>
  <dd>Boolean. Generate <a href="http://blog.teamtreehouse.com/introduction-source-maps">sourcemaps</a> for JS and CSS files?</dd>

  <dt>styles</dt>
  <dd>Object. Definition of styles for compilation. See <a href="https://github.com/webrouse/n-sandbox/wiki/Styles#configuration">Styles</a> for more information.</dd>

  <dt>sassGlobs</dt>
  <dd>Styles paths for watching changes and checking coding standards.</dd>

  <dt>sassLintConfig</dt>
  <dd>Path to <a href="https://www.npmjs.com/package/sass-lint">sass-lint</a> configuration file.</dd>

  <dt>scripts</dt>
  <dd>Object. Definition of scripts for compilation. See <a href="https://github.com/webrouse/n-sandbox/wiki/Scripts#configuration">Scripts</a> for more information.</dd>

  <dt>scriptsGlobs</dt>
  <dd>Scripts paths for watching changes and checking coding standards.</dd>

  <dt>esLintConfig</dt>
  <dd>Path to <a href="https://www.npmjs.com/package/eslint">eslint</a> configuration file.</dd>

  <dt>iconsGlobs</dt>
  <dd>Paths to SVG icons.</dd>

  <dt>iconsOutput</dt>
  <dd>Output path for generated files.</dd>

  <dt>iconsList</dt>
  <dd>List of used icons. Array of filenames without the `.svg` extension.</dd>

  <dt>iconsSassTemplate</dt>
  <dd>Template file for SASS function that embeds SVG into CSS.</dd>

  <dt>faviconPath</dt>
  <dd>Path to source SVG icon.</dd>

  <dt>faviconOutput</dt>
  <dd>Output path for icons.</dd>

  <dt>translationsGlobs</dt>
  <dd>Location of translation resources in neon format for each language.</dd>

  <dt>translationsOutput</dt>
  <dd>Output for JavaScript translation resources.</dd>

  <dt>translatorVars</dt>
  <dd>Allowed names of translator variables for message extraction from JavaScript.</dd>

  <dt>phpBin</dt>
  <dd>PHP binnary used for build-in server and tests.</dd>

  <dt>phpIni</dt>
  <dd>PHP configuration used for build-in server and tests.</dd>

  <dt>phpListen</dt>
  <dd>PHP listen address.</dd>

  <dt>phpGlobs</dt>
  <dd>PHP paths for watching changes.</dd>

  <dt>phpCodingStandards</dt>
  <dd>Path to <a href="https://github.com/Symplify/EasyCodingStandard">easy coding standard</a> config file.</dd>

  <dt>browsersyncPort</dt>
  <dd>Browsersync listen port.</dd>

  <dt>browsersyncWatch</dt>
  <dd>Files that change will cause reload of browsers connected via Browsersync.</dd>
</dl>

## Suggestions for other tasks

Here are examples of some tasks that can be useful.

### Deployment

There is a large number of [gulp plugins](https://gulpjs.com/plugins) that solve the deployment of the project, here are some.

#### FTP deployment

**Install `vinyl-ftp`**
```
npm install --save-dev vinyl-ftp
```

**Modify `gulpfile.babel.js`**
```js
import ftp from 'vinyl-ftp';

const config = {
  ftpHost: 'example.com',
  ftpUser: 'example',
  deployGlobs: ['app/**', 'vendor/**', 'log/**', 'temp/**', `${config.publicDir}/**`],
  deployCleanGlobs: ['log/**', 'temp/**'],
}

gulp.task('deploy', () => {
  if (!util.env['ftp-password']) {
    throw new Error('Please add ftp password parameter: --ftp-password ....');
  }

  const conn = ftp.create({
    host: config.ftpHost,
    user: config.ftpUser,
    password: util.env['ftp-password'],
    parallel: 10,
    log: util.log,
  });

  return merge(
    gulp.src(config.deployGlobs, { base: '.', buffer: false })
      .pipe(conn.newer('/')) // only upload newer files
      .pipe(conn.dest('/')),
    conn.clean(config.deployCleanGlobs, '.'),
  );
});
```

**Run tasks**
```
gulp --production
gulp deploy --ftp-password *****
```

Read more in [vinyl-ftp documentation](https://github.com/morris/vinyl-ftp).

#### Other plugins

* [gulp-sftp](https://www.npmjs.com/package/gulp-sftp)
* [gulp-rsync](https://www.npmjs.com/package/gulp-rsync)
* [gulp-s3-upload](https://www.npmjs.com/package/gulp-s3-upload)

### Tests

#### PHP testing

Task `test` runs [Nette Tester](https://tester.nette.org/). 

**If you want, you can use other tools**
* [PhpUnit](https://phpunit.de) &ndash; [gulp-phpunit](https://www.npmjs.com/package/gulp-phpunit)
* [Codeception](http://codeception.com) &ndash; [gulp-codeception](https://www.npmjs.com/package/gulp-codeception)

#### Scripts testing

This project doesn't contain any Javascript testing, as there are many different tools available. 

**If you want, you can choose from these, for example**
* [Webdriver.io](http://webdriver.io) &ndash; [gulp-webdriver](https://www.npmjs.com/package/gulp-webdriver)
* [Jasmine](https://jasmine.github.io/) &ndash; [gulp-jasmine](https://www.npmjs.com/package/gulp-jasmine)
* [Mocha](https://mochajs.org/) &ndash; [gulp-mocha](https://www.npmjs.com/package/gulp-mocha)
* [Karma](https://karma-runner.github.io/1.0/index.html) &ndash; [gulp-karma](https://github.com/karma-runner/gulp-karma)

## FAQ

*No questions.*

If you have a question, suggestion or problem, create a [issue](https://github.com/webrouse/n-sandbox/issues).