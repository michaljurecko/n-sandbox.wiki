* [Introduction](#introduction)
* [SVG symbols](#svg-symbols)
  * [Gulp task (SVG compilation)](#gulp-task-svg-compilation)
* [Using SVG symbols in HTML](#using-svg-symbols-in-html) 
  * [Internal reference (preferable)](#internal-reference-preferable)
  * [External reference](#external-reference)
* [Inline SVG in CSS](#inline-svg-in-css)
  * [Configuration](#configuration-1)
  * [Example usage](#example-usage)
* [Other methods](#other-methods)
* [FAQ](#faq)

## Introduction

Icons are a common part of websites. There are two main approaches:
* **[Icon fonts](https://www.sitepoint.com/introduction-icon-fonts-font-awesome-icomoon/)** like [FontAwesome](http://fontawesome.io/icons/).
  * Icon is one character from the icon font.
  * In HTML is used a empty tag styled with CSS, eg. `<i class="icon icon-car"></i>`.
  * The icon may be styled with CSS as other characters (only as a whole).
* **[Svg icons](https://css-tricks.com/using-svg/)**
  * There are several approaches: [symbols](http://tutorials.jenkov.com/svg/symbol-element.html), [fragment identifiers](https://css-tricks.com/svg-fragment-identifiers-work/), [inline SVG in CSS](https://ricostacruz.com/til/inline-svg-in-css), ...
  * The icon may be styled with CSS even **per partes** (with `<svg>` in HTML code).

This project prefers [SVG symbols](#svg-symbols) to draw icons. Secondary is used [Inline SVG in CSS](#inline-svg-in-css).

See [Icon font](https://github.com/webrouse/n-sandbox/wiki/Icon-font) page if you'd rather use icon font.

**Read more**
* [Seriously, Don’t Use Icon Fonts](https://cloudfour.com/thinks/seriously-dont-use-icon-fonts/)
* [Inline SVG vs Icon Fonts](https://css-tricks.com/icon-fonts-vs-svg)
* [Align SVG Icons to Text and Say Goodbye to Font Icons](https://blog.prototypr.io/align-svg-icons-to-text-and-say-goodbye-to-font-icons-d44b3d7b26b4)
* [SVG 'symbol' a Good Choice for Icons](https://css-tricks.com/svg-symbol-good-choice-icons)
* [Using an external SVG sprite from HTML](https://fvsch.com/code/svg-icons/symbol-sprite)
* [Svg4everybody](https://github.com/jonathantneal/svg4everybody)
* [Can you use both internal and external SVG sprites in icon systems?](http://andrewdc.com/svg-icon-system-wtfs/)

## SVG symbols

SVG images can be merged together to one file using [SVG symbols](https://css-tricks.com/svg-symbol-good-choice-icons/) (`<symbol>` tag).

```xml
<svg xmlns="http://www.w3.org/2000/svg">
  <symbol id="cat" viewBox="0 0 24 24"><path d="..."/></symbol>
  <symbol id="dog" viewBox="0 0 24 24"><path d="..."/></symbol>
  <symbol id="car" viewBox="0 0 24 24"><path d="..."/></symbol>
  <symbol id="bus" viewBox="0 0 24 24"><path d="..."/></symbol>
</svg>
```

These symbols can be **independently used and [CSS styled](https://tympanus.net/codrops/2015/07/16/styling-svg-use-content-css/)** in HTML document.

SVG symbol is referenced in HTML code using `<svg><use.../></svg>`.

### Gulp task (SVG compilation)

Gulp task `icons` compiles individual SVG icons to one SVG file using [symbols](https://github.com/webrouse/n-sandbox/wiki/Icons#svg-symbols).

For compilation is used [svg-sprite](https://github.com/jkphl/svg-sprite) library using [symbol mode](https://github.com/jkphl/svg-sprite/blob/master/docs/configuration.md#defs--symbol-mode).

![output: gulp compile-icons](https://raw.githubusercontent.com/webrouse/n-sandbox/docs-images/gulp/icons.png)

#### Configuration

* **iconsGlobs** *(array)*  
  Paths to SVG icons.
* **iconsOutput** *(string)*  
  Output path for generated files.
* **iconsList** *(array)*  
  List of used icons. Array of filenames without the `.svg` extension.

## Using SVG symbols in HTML

### Internal reference (preferable)

**Symbols are defined in `<svg>` tag in HTML code before symbol use.**

The URL in `xlink:href` is only hash - symbol name.

Using `asset` macro:
```latte
<body>
  <!-- SVG symbols definitions -->
  {asset "build/icons/symbols.svg", "%content%"|noescape}

  <!-- ... -->

  <!-- Icon usage (link to the above symbol) -->
  <svg class="icon" role="presentation">
    <use xlink:href="#check"/>
  </svg>

  <!-- ... -->
</body>
```
Output:
```html
<body>
  <!-- SVG symbols definitions, content of www/build/icons/symbols.svg -->
  <svg style="display: none;"><symbol id="check">...</symbol></svg>

  <!-- ... -->

  <!-- Icon usage (link to the above symbol) -->
  <svg class="icon" role="presentation">
    <use xlink:href="#check"/>
  </svg>

  <!-- ... -->
</body>
```

**Features**
* Definition of `<symbol>` must be directly in the HTML code.
* Faster, there is no need to load an external file.
* Shorter code (without an URL).
* Can be [styled using CSS](https://tympanus.net/codrops/2015/07/16/styling-svg-use-content-css/) (even parts).
* [Widely supported in browsers](http://caniuse.com/#feat=svg-html5).

### External reference

**Symbols are defined in external SVG file.**

The URL in `xlink:href` is the path to the SVG file followed by the hash - symbol name.

Using `asset` macro:
```latte
<svg class="icon" role="presentation">
  <use xlink:href="{asset build/icons/symbols.svg}#check"/>
</svg>
```

Output:
```html
<svg class="icon" role="presentation">
  <use xlink:href="/build/icons/symbols.0ba7c69b49.svg#check"/>
</svg>
```

**Features**
* Definition of `<symbol>` isn't directly in the HTML code.
* Loading of external file is slower than embedded SVG code.
* Longer code (because it always contains the URL).
* Can be [styled using CSS](https://tympanus.net/codrops/2015/07/16/styling-svg-use-content-css/) (even parts).
* [Not supported in IE](https://github.com/jonathantneal/svg4everybody#implementation-status) (in can be fixed using [svg4everybody](https://github.com/jonathantneal/svg4everybody)).

## Inline SVG in CSS

The `svg-icon-inline` function can embed an SVG icon directly into CSS using [data URI](https://developer.mozilla.org/en-US/docs/Web/HTTP/Basics_of_HTTP/Data_URIs).

This function is generated in task `compile-styles` and is inserted before *entrypoint* code. 

It can be used anywhere in the SASS code.

It's useful if you cannot insert SVG icon directly into HTML code using [symbols](#svg-symbols).

You can also change `fill` and `stroke` of icon ([it cannot be set in CSS](https://stackoverflow.com/questions/21509982/change-svg-fill-color-in-before-or-after-css)).

### Configuration

* **iconsSassTemplate** *(string)*  
  Template file for SASS function that embeds SVG into CSS.  
  Default: [resources/styles/vendor/icons/_icons.scss.tmpl](https://github.com/webrouse/n-sandbox/blob/master/resources/styles/vendor/icons/_icons.scss.tmpl)

### Example usage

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

**Read more**
* [Coloring SVGs in CSS Background Images](https://codepen.io/noahblon/post/coloring-svgs-in-css-background-images)
* [Optimizing SVGs in data URIs](https://codepen.io/tigt/post/optimizing-svgs-in-data-uris)


## Other methods

* [SVG fragment identifiers](http://caniuse.com/#feat=svg-fragment) `<img src="views.svg#check">`. It isn't supported in the Safari.
* See [output modes](https://github.com/jkphl/svg-sprite/blob/master/docs/configuration.md#output-modes) in [svg-sprite](https://github.com/jkphl/svg-sprite) library, only `«symbol»` mode was described in this page.

## FAQ

*No questions.*

If you have a question, suggestion or problem to create [issue](https://github.com/webrouse/n-sandbox/issues). 