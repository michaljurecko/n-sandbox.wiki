* [Gulp task](#gulp-task)
* [How does it work?](#how-does-it-work)
* [FAQ](#faq)

## Gulp task

The task `lint-styles` checks styles coding standards using [sass-lint](https://github.com/sasstools/sass-lint). 

It is included in the `styles` task, which also [compile styles](https://github.com/webrouse/n-sandbox/wiki/Styles).

![output: gulp lint-styles](https://raw.githubusercontent.com/webrouse/n-sandbox/docs-images/gulp/lint-styles.png)

Sass-lint currently [not support --fix flag](https://github.com/sasstools/sass-lint/pull/1089). This feature should be supported shortly.

## How does it work?

* Configuration is stored in [resources/styles/.sass-lint.yml](https://github.com/webrouse/n-sandbox/blob/master/resources/styles/.sass-lint.yml).
* Rules are from [Airbnb CSS / Sass Styleguide](https://github.com/airbnb/css) (3k+ stars), there are also explained.
* In this way, you can learn SCSS best practices and prevent errors.
* Feel free to add additional rules or turn off the ones that annoy you.
* You can configure rules inside of a file using [configuration comments](https://github.com/sasstools/sass-lint#disabling-linters-via-source).

## FAQ

*No questions.*

If you have a question, suggestion or problem, create a [issue](https://github.com/webrouse/n-sandbox/issues).