* [Introduction](#introduction)
* [SASS](#sass)
  * [Directory structure](#directory-structure)
  * [Import from `node_modules`](#import-from-node_modules)
* [Autoprefixer](#autoprefixer)
* [Gulp task](#gulp-task)
  * [Configuration](#configuration)
  * [Icon font styles](#icon-font-styles)
* [FAQ](#faq)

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
* [Tips And Tricks For Print Style Sheets](https://www.smashingmagazine.com/2013/03/tips-and-tricks-for-print-style-sheets/)
* [The 100% correct way to do CSS breakpoints](https://medium.freecodecamp.org/the-100-correct-way-to-do-css-breakpoints-88d6a5ba1862).
* [Breakpoints-sass](https://www.npmjs.com/package/breakpoint-sass) (see [_breakpoints.scss](https://github.com/webrouse/n-sandbox/blob/master/resources/styles/base/_breakpoints.scss) in the project)
* Mixins libraries: [Bourbon](http://bourbon.io) ([npm](https://www.npmjs.com/package/bourbon)), [Compass](http://compass-style.org) ([npm](https://www.npmjs.com/package/compass-mixins)).
* Grids libraries: [Neat](http://neat.bourbon.io/) ([npm](https://www.npmjs.com/package/node-neat#gulpjs-usage)), [Susy](http://oddbird.net/susy) ([npm](https://www.npmjs.com/package/susy))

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
|   |– <b>icons/</b>            # Template of function for SVG embedding
|   ...
|
|– <b>base/</b>                 # Boilerplate code for the project
|   |– <b>_base.scss</b>        # Standard styles for commonly used HTML elements
|   |– <b>_breakpoints.scss</b> # Responsive breakpoints definitions
|   |– <b>_fonts.scss</b>       # @font-face declarations
|   |– <b>_typography.scss</b>  # Typography rules
|   |– <b>_helpers.scss</b>     # CSS helper classes
|   |– <b>_nittro.scss</b>      # Styles for Nittro framework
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

### Import from `node_modules`

You can easily import files from `node_modules` using `~` (tilde) prefix.

This functionality is provided by [node-sass-tilde-importer](https://www.npmjs.com/package/node-sass-tilde-importer). It's widely supported in IDEs.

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
Compress output with <a href="https://www.npmjs.com/package/cssnano">Cssnano</a>? Global option, can be overridden, see *styles*.
* **styles** *(object)*  
Definition of styles for compilation.
  * **key** *(string)*  
    Output file.
  * **value** *(object)*  
    Options. *entrypoint* key is mandatory.
    * **compress** *(boolean)*   
       Compress? Overrides global *compressCss*.
    * **autoprefixer** *(boolean)*  
       Use [Autoprefixer](#autoprefixer )? Default `true`.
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

### SASS function for embedding SVG icons

The `svg-icon-inline` function can embed an SVG icon directly into CSS using [data URI](https://developer.mozilla.org/en-US/docs/Web/HTTP/Basics_of_HTTP/Data_URIs).

You can also change `fill` and `stroke` of icon ([it cannot be set in CSS](https://stackoverflow.com/questions/21509982/change-svg-fill-color-in-before-or-after-css)).

The function definition is inserted before the *entrypoint* code.

**Read more in [Icons: Inline SVG in CSS](https://github.com/webrouse/n-sandbox/wiki/Icons#inline-svg-in-css) page.**

#### Example usage

SCSS code:
```scss
.icon-check {
  display: inline-block;
  width: 32px;
  height: 32px;

  &::before {
    $fill: blue;   // optional
    $stroke: gray; // optional
    content: svg-icon-inline("check", $fill, $stroke);
    // OR as background
    // content: ' ';
    // background-image: svg-icon-inline("check", $fill, $stroke);
    // background-size: 100% 100%;
  }
}
```

Output CSS code:
```css
.icon-check { 
  display: inline-block;
  width: 32px;
  height: 32px;
}

.icon-check::before { 
  content: url("data:image/svg+xml,..."); 
}
```

## FAQ

*No questions.*

If you have a question, suggestion or problem, create a [issue](https://github.com/webrouse/n-sandbox/issues).