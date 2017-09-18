* [Introduction](#introduction)
* [SASS](#sass)
  * [Import from `node_modules`](#import-from-node_modules)
  * [Directory structure](#directory-structure)
* [Autoprefixer](#autoprefixer)
* [Gulp task](#gulp-task)
  * [Configuration](#configuration)
  * [Icon font styles](#icon-font-styles)

## Introduction

[A language compiled to CSS](https://github.com/showcases/css-preprocessors) can simplify and speed up web development.  
It uses variables, cycles, functions and other elements known from programming languages.  
Read more in [Why Pre-Processing CSS?](https://htmlmag.com/article/an-introduction-to-css-preprocessors-sass-less-stylus).

Styles in this project are written in [SASS language](#sass) that is compiled into CSS.

## SASS

**Why SASS?**
* [Rich features](http://sass-lang.com/guide): variables, nesting, mixins, inheritance and other.
* It's [faster](https://www.solitr.com/blog/2014/01/css-preprocessor-benchmark) than [Less](http://lesscss.org) with [libsass](http://sass-lang.com/libsass) C++ implementation. [Ruby](https://www.devbridge.com/articles/increasing-sass-compiling-performance-or-when-every-second-counts) is no longer needed.
* It has a [clear](https://www.linkedin.com/pulse/less-vs-sass-its-time-switch-alessio-pellegrini) `.scss` syntax based on CSS (don't use old `.sass` syntax).

**Read more**
* [Example SCSS code](https://github.com/cakebaker/scss-syntax.vim/blob/master/example.scss).
* [SCSS playground](http://sassmeister.com).
* [The 100% correct way to do CSS breakpoints](https://medium.freecodecamp.org/the-100-correct-way-to-do-css-breakpoints-88d6a5ba1862).
* [Breakpoints-sass](https://www.npmjs.com/package/breakpoint-sass) (see [_breakpoints.scss](https://github.com/webrouse/n-sandbox/blob/master/resources/styles/base/_breakpoints.scss))
* Mixins libraries: [Bourbon](http://bourbon.io) ([npm](https://www.npmjs.com/package/bourbon)), [Compass](http://compass-style.org) ([npm](https://www.npmjs.com/package/compass-mixins)).
* Grids libraries: [Neat](http://neat.bourbon.io/) ([npm](https://www.npmjs.com/package/node-neat#gulpjs-usage)), [Susy](http://oddbird.net/susy) ([npm](https://www.npmjs.com/package/susy))

### Import from `node_modules`

You can easily import files from `node_modules` using `~` (tilde) prefix.

This functionality is ensured by [node-sass-tilde-importer](https://www.npmjs.com/package/node-sass-tilde-importer). It's widely supported in IDEs.

```sass
// main.scss
// ...
// 2. Vendors
@import
"~normalize.css/normalize",
"~breakpoint-sass/stylesheets/breakpoint",
"vendor/nittro";
// ...
```

### Directory structure

Structure of stylesheets in this project is based on [sass-boilerplate](https://github.com/HugoGiraudel/sass-boilerplate) using the [7-1 pattern](https://sass-guidelin.es/#the-7-1-pattern).

File that has a name beginning with `_` (underscore) is a partial.  
That means it will be imported to the main stylesheet.

Source stylesheets are stored in [resources/styles](https://github.com/webrouse/n-sandbox/tree/master/resources/styles):
<pre>
<b>resources/styles/</b>
|
|– <b>abstracts/</b>            # Tools and helpers used across the project
|   |– <b>_variables.scss</b>   # Global variables
|   |– <b>_functions.scss</b>   # Global functions
|   |– <b>_mixins.scss</b>      # Global mixins
|   ...
|
|– <b>vendor/</b>               # External libraries and frameworks
|   |– <b>icons/</b>            # Template of icons font styles 
|   |– <b>_nittro.scss</b>      # Styles for Nittro framework
|   ...
|
|– <b>base/</b>                 # Boilerplate code for the project
|   |– <b>_base.scss</b>        # Standard styles for commonly used HTML elements
|   |– <b>_helpers.scss</b>     # CSS helper classes
|   |– <b>_fonts.scss</b>       # @font-face declarations
|   |– <b>_typography.scss</b>  # Typography rules
|   |– <b>_breakpoints.scss</b> # Responsive breakpoints definitions
|   ...
|
|– <b>layout/</b>               # Main parts, grid system, forms, etc.
|   |– <b>_print.scss</b>       # Print specific styles
|   |– <b>_header.scss</b>      # Header
|   |– <b>_footer.scss</b>      # Footer
|   ...
|
|– <b>components/</b>           # Small components, widgets
|   |– <b>_button.scss</b>      # Buttons
|   |– <b>_flashes.scss</b>     # Flash messages
|   ...
|
|– <b>pages/</b>                # Pages specific styles
|   |– <b>_home.scss</b>        # Home specific styles
|   ...
|
|– <b>themes/</b>               # Application themes
|   |– <b>_default.scss</b>     # Default theme
|   ...
|
|– <b>.sass-lint.yml</b>        # Styles coding standards
`– <b>main.scss</b>             # Main Sass file, only imports
</pre>

## Autoprefixer

[Autoprefixer](https://github.com/postcss/autoprefixer) is [PostCSS](https://github.com/postcss/postcss) plugin that adds [vendor prefixes](https://developer.mozilla.org/en-US/docs/Glossary/Vendor_Prefix) to CSS.

Your code can be cleaner and you will never forget any vendor prefix. 

Required prefixes are automatically determined using [browserslist](https://github.com/ai/browserslist) and [caniuse](http://caniuse.com) libraries.

All you need to do is specify supported browsers using `browserslist` key in [package.json](https://github.com/webrouse/n-sandbox/blob/master/package.json):
```json
{
  "browserslist": [
    "> 1%",
    "Last 3 versions",
    "IE 10"
  ]
}
```

`browserslist` is also used by [babel-preset-env](https://github.com/babel/babel-preset-env) (see [Scripts](https://github.com/webrouse/n-sandbox/wiki/Scripts)). 

You can test which browsers match `browserslist` using [this page](http://browserl.ist/?q=%3E+1%25%2C+Last+3+versions%2C+IE+10). 

## Gulp task

Gulp task `compile-styles` compiles stylesheets according configuration.

It is included in the `styles` task, which also checks [styles codding standards](https://github.com/webrouse/n-sandbox/wiki/Styles-coding-standards).

![output: gulp compile-styles](https://raw.githubusercontent.com/webrouse/n-sandbox/docs-images/gulp/compile-styles.png)

For compilation of optimized CSS for production use `--production` flag.

### Configuration

* **compressCss** *(boolean)*  
Compress output with <a href="https://www.npmjs.com/package/cssnano">cssnano</a>? Global option, can be overridden, see *styles*.
* **styles** *(object)*  
Definition of styles for compilation.
  * **key** *(string)*  
    Output file.
  * **value** *(object)*  
    Options. *entrypoint* is mandatory.
    * **compress** *(boolean)*   
       Compress? Overrides global *compressCss*.
    * **icons** *(boolean)*   
       Include [icon font styles](#icon-font-styles)? Default `false`.
    * **autoprefixer** *(boolean)*  
       Use [autoprefixer](#autoprefixer )? Default `true`.
    * **entrypoint** *(string)*  
        Path to main SCSS file.

#### Example

```js
const production = !!util.env.production;

const config = {
  compressCss: production,
  // ...
  styles: {
    'css/front.css': {
      icons: true, // include icon font styles, default false
      entrypoint: 'resources/styles/front/main.scss',
    },
    'css/admin.css': {
      compress: false, // disable compession, override global compressCss
      autoprefixer: false, // disable autoprefixer, default true
      entrypoint: 'resources/styles/admin/main.scss',
    },
  },
  // ...
}
```

### [Icon font](https://github.com/webrouse/n-sandbox/wiki/Icon-font) styles

Gulp task `compile-styles` also generates [icon font](https://stackoverflow.com/questions/15503139/icon-fonts-how-do-they-work) (if `icons` option is `true`).  
The generated font is very optimized. Only the specified icons are included.   
The source can be any SVG icons (default [Material Design Icons](https://materialdesignicons.com/)).  

**Read more in [Icon font](https://github.com/webrouse/n-sandbox/wiki/Icon-font).**

**In addition to fonts, styles are also generated.**

That allow the use of icons in the same way as [FontAwesome](http://fontawesome.io/examples/#basic):
```html
<i class="icon icon-check"></i>
```
#### Template

The SCSS styles are generated from the template: [resources/styles/vendor/icons/_icons.scss.tmpl](https://github.com/webrouse/n-sandbox/blob/master/resources/styles/vendor/icons/_icons.scss.tmpl).

Example of the generated SCSS styles compiled to CSS:
```css
@font-face { ... }

.icon::before {
  font-family: "icons";
  font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  font-style: normal;
  font-variant: normal;
  font-weight: normal;
  speak: none;
  text-decoration: none;
  text-transform: none; 
}

.icon-alert-outline::before { content: "\E001"; }

.icon-check::before { content: "\E002"; }

.icon-close::before { content: "\E003"; }

.icon-information-outline::before { content: "\E004"; }

/* Follow styles from the entrypoint ... */
```

**The generated icons SCSS code is attached before the entrypoint code.**  
This allows you to use **generated mixins and functions in your own code**,  
see [resources/styles/vendor/icons/_icons.scss](https://github.com/webrouse/n-sandbox/blob/master/resources/styles/vendor/icons/_icons.scss) for reference (placeholder file).

Example of using generated mixin and function:
```scss
// resources/styles/components/_flashes.scss

// Flash messages with icon
%nittro-flash-with-icon {
  padding-left: 20px;

  &::before {
    @include icon-styles;               // <--- using the generated mixin
    // ...
  }
}

.nittro-flash-warning {
  @extend %nittro-flash-with-icon;

  &::before {
    content: icon-char(alert-outline);  // <--- using the generated function
  }
}
```