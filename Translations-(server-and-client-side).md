* [Introduction](#introduction)
* [Server side](#server-side)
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

If you have a question, suggestion or problem to create [issue](https://github.com/webrouse/n-sandbox/issues).

### What if I have a one-language page and do not want translations?

In this case, you need to change the configuration of extension.

Other parts of the project may be left unchanged.

In case of one language is also good to **separate messages and source code**.

Modify configuration of [Kdyby/Translation](https://github.com/Kdyby/Translation):
```yaml
# app/config/extensions/tranlsation.neon

extensions:
    translation: Kdyby\Translation\DI\TranslationExtension

translation:
    dirs:
        - %appDir%/../resources/translations
    default: cs
    whitelist: [cs]
    fallback: [cs]
```

If you decide to add another language in the future, it will be very easy.

By separating messages from code, you can simply check the spelling.

