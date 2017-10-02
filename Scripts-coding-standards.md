* [Gulp task](#gulp-task)
* [How does it work?](#how-does-it-work)
* [FAQ](#faq)

## Gulp task

The task `lint-scripts` checks scripts coding standards using [ESlint](https://eslint.org). 

It is included in the `scripts` task, which also [compile scripts](https://github.com/webrouse/n-sandbox/wiki/Scripts).

![output: gulp lint-scripts](https://raw.githubusercontent.com/webrouse/n-sandbox/docs-images/gulp/lint-scripts.png)

Append `--fix` flag  to automatically fix issues.

![output: gulp lint-scripts --fix](https://raw.githubusercontent.com/webrouse/n-sandbox/docs-images/gulp/lint-scripts-fix.png)

## How does it work?

* Configuration is stored in [resources/scripts/.eslintrc.yml](https://github.com/webrouse/n-sandbox/blob/master/resources/scripts/.eslintrc.yml).
* Rules are from [Airbnb JavaScript Guide](https://github.com/airbnb/javascript) (58k+ stars), there are also explained.
* In this way, you can learn JavaScript best practices and prevent errors.
* Feel free to add additional rules or turn off the ones that annoy you.
* You can configure rules inside of a file using [configuration comments](https://eslint.org/docs/user-guide/configuring#configuring-rules).

## FAQ

*No questions.*

If you have a question, suggestion or problem, create a [issue](https://github.com/webrouse/n-sandbox/issues).