## Introduction

Trasnlation resources use [neon](https://ne-on.org/) format and are stored in [resources/translations](https://github.com/webrouse/n-sandbox/tree/master/resources/translations).

## Server side

The server side uses [Kdyby/Translation](https://github.com/Kdyby/Translation).

Read [documentation](https://github.com/Kdyby/Translation/blob/master/docs/en/index.md) for more information.

## Client side

The client side uses [BazingaTranslator](https://github.com/willdurand/BazingaJsTranslationBundle/blob/master/Resources/js/translator.js) that is compatible with Kdyby/Translation.

### JavaScript resources

Task `compile-scripts` extracts used translation messages from scripts compiled with Rollup.

List of used messages and resources (in `neon` format) are then transformed to JavaScript resources.

**Translator calls are searched only in the Rollup output, not in the `libs`.**

On client side is used [BazingaTranslator](https://github.com/willdurand/BazingaJsTranslationBundle/blob/master/Resources/js/translator.js) that is compatible with [Kdyby/Translation](https://github.com/Kdyby/Translation).

**For more information, see:**
* `LocalizationPlugin` in [gulpfile.babel.js](https://github.com/webrouse/n-sandbox/blob/master/gulpfile.babel.js)
* page [Translations (server and client side)](https://github.com/webrouse/n-sandbox/wiki/Translations-(server-and-client-side))

### Configuration

* **localeGlobs** *(string or array)*  
Location of locales in `neon` format for each language.  
Default `resources/locales/*/*.*.neon`.

* **localeOutput** *(string)*  
Output for JavaScript locales.  
Default `js/locales/*`.

* **translatorVars** *(string)*  
Allowed names of translator variables for message extraction.  
Default `['translator', 't']`.

### Example

Locale, `locales/en/messages.en.neon`:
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

Generated JavaScript locale, `www/build/js/locales/en.624a3ae1f2.js`:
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