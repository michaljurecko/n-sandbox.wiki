
## Usage in the project

### Method 1: external reference

Loading a SVG symbol (icon) from a shared file using the `<svg><use.../></svg>` tag.

**It contains URL to the SVG file followed by the symbol name as hash (eg. `#check`).**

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
* Definition of `<symbol>` may not be directly in the HTML code.
* Loading of external file is slower than embedded SVG code.
* Longer code (because it always contains the URL).
* Can be [styled using CSS](https://tympanus.net/codrops/2015/07/16/styling-svg-use-content-css/) (even parts).
* [Not supported in IE](https://github.com/jonathantneal/svg4everybody#implementation-status) (in can be fixed using [svg4everybody](https://github.com/jonathantneal/svg4everybody)).

### Method 2: internal reference (preferable)

Loading a SVG symbol (icon) from a embedded code using the `<svg><use.../></svg>` tag.

**It contains only symbol name as hash (eg. `#check`). Definitions are located before.**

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
* Widely supported in browsers.

### Other methods

* [SVG fragment identifiers](http://caniuse.com/#feat=svg-fragment), `<img src="views.svg#check">`, are not supported in Safari.
* See other [output modes](https://github.com/jkphl/svg-sprite/blob/master/docs/configuration.md#output-modes) in [svg-sprite](https://github.com/jkphl/svg-sprite) library, only `«symbol»` mode is used in the project. 

##x

* [Icon font](https://github.com/webrouse/n-sandbox/wiki/Icon-font)

SVG browsers support:
* [Inline SVG in HTML5](http://caniuse.com/#feat=svg-html5)
* [SVG in CSS backgrounds](http://caniuse.com/#feat=svg-css)

**Read more**
* [Align SVG Icons to Text and Say Goodbye to Font Icons](https://blog.prototypr.io/align-svg-icons-to-text-and-say-goodbye-to-font-icons-d44b3d7b26b4)
* [Inline SVG vs Icon Fonts](https://css-tricks.com/icon-fonts-vs-svg)
* [SVG 'symbol' a Good Choice for Icons](https://css-tricks.com/svg-symbol-good-choice-icons)
* [Coloring SVGs in CSS Background Images](https://codepen.io/noahblon/post/coloring-svgs-in-css-background-images)
* [Using an external SVG sprite from HTML](https://fvsch.com/code/svg-icons/symbol-sprite)
* [Svg4everybody](https://github.com/jonathantneal/svg4everybody)
* [Can you use both internal and external SVG sprites in icon systems?](http://andrewdc.com/svg-icon-system-wtfs/)
* [Optimizing SVGs in data URIs](https://codepen.io/tigt/post/optimizing-svgs-in-data-uris)
* [gulp-svg-symbols](https://github.com/Hiswe/gulp-svg-symbols)