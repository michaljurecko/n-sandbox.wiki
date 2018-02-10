This tutorial is a **practical introduction** to working with this sandbox.

For a better understanding of a specific area, read pages [listed in the Home page](https://github.com/webrouse/n-sandbox/wiki).

**Content**
* [Create a new project](#create-a-new-project)
* [Install dependencies](#install-dependencies)
* [Start of development](#start-of-development)
* [Custom favicon](#custom-favicon)
* [Create a JavaScript service](#create-a-javascript-service)
* [Let's change the brand color](#lets-change-the-brand-color)
* [FAQ](#faq)

## Create a new project

**Create a new project using [composer](https://getcomposer.org/)**
```
composer create-project webrouse/n-sandbox path/to/install
cd path/to/install
```

You might be interested in [Directory structure](https://github.com/webrouse/n-sandbox/wiki/Directory-structure).

## Install dependencies

**Install the `gulp` command**
```
sudo npm install --global gulp-cli
```

**Install JavaScript dependencies using [npm](https://www.npmjs.com/get-npm)**
```
npm install
```

## Test your environment

The following commands should give you some similar output. Run them in the project directory!

**`nodejs -v`**
```
v8.9.3
```

**`npm -v`**
```
5.6.0
```

**`gulp -v`**
```
[12:43:06] Failed to load external module @babel/register
[12:43:06] Requiring external module babel-register
[12:43:06] CLI version 2.0.1
[12:43:06] Local version 4.0.0
```

## Start of development

**Set project name, license, authors, ...**
* [composer.json](https://github.com/webrouse/n-sandbox/blob/master/composer.json)
* [package.json](https://github.com/webrouse/n-sandbox/blob/master/package.json)
* [app/config/extensions/monolog.neon](https://github.com/webrouse/n-sandbox/blob/master/app/config/extensions/monolog.neon) (for logs)

**Run development server with Gulp `serve` task**
```
gulp serve
```

The `serve` task
* compiles assets (it includes [default](https://github.com/webrouse/n-sandbox/wiki/Gulp#gulp-or-gulp-default) task)
* runs [PHP built-in server](http://php.net/manual/en/features.commandline.webserver.php) on `localhost:8000`  using project [php.ini](https://github.com/webrouse/n-sandbox/blob/master/php.ini)
* runs [Browsersync](https://github.com/webrouse/n-sandbox/wiki/Browsersync) server on `localhost:3000` (it proxy request to PHP server). 
* watches for changes and recompile assets + reload browsers

**Visit `http://localhost:3000/checker`**
* Check minimal requirements.
* If some issues, install the missing PHP extensions.

**Visit `http://localhost:3000` in your browser to see the welcome page.**

The `gulp serve` process needs to be restarted only if you modify [gulpfile.babel.js](https://github.com/webrouse/n-sandbox/blob/master/gulpfile.babel.js).

See all tasks in [Gulp: List of all project tasks](https://github.com/webrouse/n-sandbox/wiki/Gulp#list-of-all-project-tasks).

## Custom favicon

Modify [resources/graphic/favicon.svg](https://github.com/webrouse/n-sandbox/blob/master/resources/graphic/favicon.svg) in your favorite vector graphics editor.

**Process `gulp serve` that runs in the background will do all the work.**
* It generates `ico` favicon in `www/favicon.icon` and `www/build/icons/favicon.#.ico`.
* It generates `png` favicon in `www/build/icons/favicon.#.png`.
* It generates `png` touch icon in `www/build/icons/apple.#.png`.
* It also reloads your browsers to make changes visible.
* `#` in filenames is content hash for [Cache busting](https://github.com/webrouse/n-sandbox/wiki/Assets-cache-busting).

Read more in [Favicon and touch icons](https://github.com/webrouse/n-sandbox/wiki/Favicon-and-touch-icons).

## Create a JavaScript service

**A simple service counts how many pixels mouse traveled across the screen.**

The output is displayed in `<div class="mouse-ran"></div>`.

In this example is used Nittro [DI](https://github.com/nittro/nittro/wiki/Dependency-Injection-%26-Bootstrap) and [Routing](https://github.com/nittro/nittro/wiki/Routing).

Create service file `resources/scripts/app/MouseRan.js`
```js
export default class MouseRan {
  constructor(router, translator) {
    this._ = { router, translator };
    this.x = null;
    this.y = null;
    this.distance = 0;
    this.element = null;
    this.attachEvents();
  }

  attachEvents() {
    this._.router.getDOMRoute('.mouse-ran').on('match', (evt) => {
      this.element = evt.data[0];
      this.update();
    });

    document.addEventListener('mousemove', (evt) => {
      if (this.x && this.y) {
        this.distance += Math.sqrt(((this.x - evt.clientX) ** 2) + ((this.y - evt.clientY) ** 2));
        this.update();
      }
      this.x = evt.clientX;
      this.y = evt.clientY;
    });
  }

  update() {
    if (this.element) {
      this.element.innerHTML = this._.translator.transChoice('mouseRan', Math.round(this.distance));
    }
  }
}
```

Register service in [resources/scripts/bootstrap.js](https://github.com/webrouse/n-sandbox/blob/master/resources/scripts/bootstrap.js):
```js
// ....
import MouseRan from './app/MouseRan';

const builder = new Nittro.DI.ContainerBuilder({{
  // ...
  services: {
    mouseRan: { factory: MouseRan, run: true },
  },
  // ...
})
```
Add translations to `resources/translations/*/messages.*.neon`
```yaml
# resources/translations/en/messages.en.neon
mouseRan: Mouse ran one pixel.|Mouse ran %count% pixels.

# resources/translations/cs/messages.cs.neon
mouseRan: Myš prošla jeden pixel.|Myš prošla %count% pixely.|Myš prošla %count% pixelov.

# resources/translations/sk/messages.sk.neon
mouseRan: Myš prešla jeden pixel.|Myš prešla %count% pixely.|Myš prešla %count% pixelov.
```

Modify `app/modules/Front/templates/Homepage/default.latte`
```html
<div class="mouse-ran"></div>
```

**Scripts are compiled and browsers are reloaded with `gulp serve` in the background.**

Read more in [Scripts](https://github.com/webrouse/n-sandbox/wiki/Scripts), [Scripts coding standards](https://github.com/webrouse/n-sandbox/wiki/Scripts-coding-standards) and [Translations](https://github.com/webrouse/n-sandbox/wiki/Translations-(server-and-client-side)).

## Let's change the brand color

Try change the `$brand-color` in [resources/styles/abstracts/_variables.scss](https://github.com/webrouse/n-sandbox/blob/master/resources/styles/abstracts/_variables.scss).
```scss
// Main brand color
$brand-color: rgb(215, 0, 62) !default;
```

Page colors are automatically [derived](https://robots.thoughtbot.com/controlling-color-with-sass-color-functions) from the specified color.

Read more in [Styles](https://github.com/webrouse/n-sandbox/wiki/Styles) and [Styles coding standards](https://github.com/webrouse/n-sandbox/wiki/Styles-coding-standards).

## FAQ

*No questions.*

If you have a question, suggestion or problem, create a [issue](https://github.com/webrouse/n-sandbox/issues).