* [Gulp task](#gulp-task)
* [How does it work?](#how-does-it-work)
* [FAQ](#faq)

## Gulp task

The task `lint-php` checks PHP coding standards using [easy-coding-standard](https://packagist.org/packages/symplify/easy-coding-standard).

![output: gulp lint-php](https://raw.githubusercontent.com/webrouse/n-sandbox/docs-images/gulp/lint-php.png)

Append `--fix` flag  to automatically fix issues.

![output: gulp lint-php --fix](https://raw.githubusercontent.com/webrouse/n-sandbox/docs-images/gulp/lint-php-fix.png)

## How does it work?
* Configuration is stored in [coding-standard.neon](https://github.com/webrouse/n-sandbox/blob/master/coding-standard.neon).
* Rules are from [nette/coding-standard](https://github.com/nette/coding-standard) repository.
* Feel free to add more rules from:
  * [Symplify/CodingStandard](https://github.com/Symplify/CodingStandard)
  * [slevomat/coding-standard](https://github.com/slevomat/coding-standard)

## FAQ

*No questions.*

If you have a question, suggestion or problem, create a [issue](https://github.com/webrouse/n-sandbox/issues).