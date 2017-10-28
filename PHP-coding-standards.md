* [Gulp tasks](#gulp-tasks)
  * [gulp lint-php](#gulp-lint-php)
  * [gulp ecs](#gulp-ecs)
  * [gulp phpstan](#gulp-phpstan)
* [FAQ](#faq)

## Gulp tasks

### `gulp lint-php`

The task `lint-php` runs the tasks `ecs` and `phpstan` sequentially.

### `gulp ecs`

The task `ecs` checks PHP coding standards using [easy-coding-standard](https://packagist.org/packages/symplify/easy-coding-standard).

![output: gulp ecs](https://raw.githubusercontent.com/webrouse/n-sandbox/docs-images/gulp/ecs.png)

Append `--fix` flag  to automatically fix issues.

![output: gulp ecs --fix](https://raw.githubusercontent.com/webrouse/n-sandbox/docs-images/gulp/ecs-fix.png)

#### How does it work?
* Configuration is stored in [coding-standard.neon](https://github.com/webrouse/n-sandbox/blob/master/coding-standard.neon).
* Rules are from [nette/coding-standard](https://github.com/nette/coding-standard) repository.
* Feel free to add more rules from:
  * [Symplify/CodingStandard](https://github.com/Symplify/CodingStandard)
  * [slevomat/coding-standard](https://github.com/slevomat/coding-standard)

### `gulp phpstan`

The task `phpstan` checks PHP code using [phpstan](https://packagist.org/packages/phpstan/phpstan).

Phpstan statically analyzes your code and finds bugs in types, variables, ...

![output: gulp phpstan](https://raw.githubusercontent.com/webrouse/n-sandbox/docs-images/gulp/phpstan.png)

#### How does it work?
* Configuration is stored in [phpstan.neon](https://github.com/webrouse/n-sandbox/blob/master/phpstan.neon).
* Rules are from [phpstan](https://github.com/phpstan/phpstan) and [phpstan-nette](https://github.com/phpstan/phpstan-nette) repository.

## FAQ

*No questions.*

If you have a question, suggestion or problem, create a [issue](https://github.com/webrouse/n-sandbox/issues).