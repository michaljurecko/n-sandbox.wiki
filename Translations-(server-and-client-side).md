* [Introduction](#introduction)
* [Server side](#server-side)
  * [Router](#router)
* [Client side](#client-side)
  * [JavaScript resources](#javascript-resources)
  * [Configuration](#configuration)
  * [Example](#example)
* [Missing translation key](#missing-translation-key)
* [FAQ](#faq)

## Introduction

Translation resources use [neon](https://ne-on.org/) format and are stored in [resources/translations](https://github.com/webrouse/n-sandbox/tree/master/resources/translations).

## Server side

The server side uses [Kdyby/Translation](https://github.com/Kdyby/Translation).

Configuration is stored in [app/config/extensions/translation.neon](https://github.com/webrouse/n-sandbox/blob/master/app/config/extensions/translation.neon).

Read [documentation](https://github.com/Kdyby/Translation/blob/master/docs/en/index.md) for more information.

### Router

Locale is first parameter of URL: `[<locale>/]<presenter>/<action>`.

It's optional, and if not defined, default locale is used.

Corresponding code:
```php
// app/router/RouterFactory.php

$routes[] = new Route('[<locale>/]<presenter>/<action>',
    [
        'module' => 'Front',
        'presenter' => 'Homepage',
        'action' => 'default',
        'locale' => [
            // default locale, eg. "cs"
            Route::VALUE => $translator->getDefaultLocale(),
            // pattern from available locales, eg. "cs|sk|en"
            Route::PATTERN => implode('|', $translator->getAvailableLocales()),
        ],
    ]
);
```

## Client side

The client side uses [BazingaTranslator](https://github.com/willdurand/BazingaJsTranslationBundle/blob/master/Resources/js/translator.js) that is compatible with Kdyby/Translation.

### JavaScript resources

Task `compile-scripts` extracts used translation messages from scripts compiled with Rollup.

List of used messages and resources in `neon` format are transformed to JavaScript resources.

**Translator calls are searched only in the Rollup output, not in the `libs`.**

This feature is provided with `LocalizationPlugin` in [gulpfile.babel.js](https://github.com/webrouse/n-sandbox/blob/master/gulpfile.babel.js)

### Configuration

* **translationsGlobs** *(string or array)*  
Location of translation resources in `neon` format for each language.  
Default `resources/translations/*/*.*.neon`.

* **translationsOutput** *(string)*  
Output for JavaScript translation resources.  
Default `js/translations/*`.

* **translatorVars** *(string)*  
Allowed names of translator variables for message extraction.  
Default `['translator', 't']`.

### Example

English `messages` resource, `translations/en/messages.en.neon`:
```yaml
app:
    started: Application successfully launched.
hello: Hello %name%
applesCount: There is one apple|There are %count% apples
serverSide: This message is used only on the server side.
```

Script, `resources/scripts/bootstrap.js`:
```js
/* global Translator */

console.log(Translator.trans('app.started'));
console.log(Translator.trans('hello', { name: "John" }));
console.log(Translator.transChoice('applesCount', 1));
console.log(Translator.transChoice('applesCount', 10));
```

Generated JavaScript locale, `www/build/js/translations/en.<hash>.js`:
```js
Translator.fromJSON({
  "locale": "en",
  "translations": {
    "en": {
      "messages": {
        "app.started": "Application successfully launched.",
        "hello": "Hello %name%",
        "applesCount": "There is one apple|There are %count% apples"
      }
    }
  }
});
```

Browser output:
```
Application successfully launched.
Hello John
There is one apple
There are 10 apples
```

## Missing translation key

**Server side**

Missing translations for keys in PHP code appear in Tracy bar.

![missing key client](https://raw.githubusercontent.com/webrouse/n-sandbox/docs-images/gulp/missing-key-server.png)

**Client side**

Missing translations for keys in JS code appear in console.

![missing key client](https://raw.githubusercontent.com/webrouse/n-sandbox/docs-images/gulp/missing-key-client.png)

## FAQ

If you have a question, suggestion or problem, create a [issue](https://github.com/webrouse/n-sandbox/issues).

### What if I have a one-language site and I don't want translations?

It is only necessary to set the language in the configuration:
```yaml
# app/config/extensions/translation.neon

extensions:
    translation: Kdyby\Translation\DI\TranslationExtension

translation:
    dirs:
        - %appDir%/../resources/translations
    default: cs
    whitelist: [cs]
    fallback: [cs]
```

It is good to **leave messages and source code separate**.

If you decide to add another language in the future, it will be very easy.

By separating messages from code, you can simply check the spelling if needed.

