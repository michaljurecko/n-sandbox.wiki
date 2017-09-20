* [Introduction](#introduction)
  * [Icon font](icon-font)
  * [Direct use of SVG icons](direct-use-of-svg-icons)

## Introduction

### Icon font

### Direct use of SVG icons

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

## Add icon font support

Install dependencies:
```
npm install --save-dev gulp-iconfont gulp-iconfont-css gulp-rev-replace
```

Modify `gulpfile.babel.js`:
```js
// Build config
const config = {
  // ...
  styles: {
    'css/app.css': {
      icons: true,
      entrypoint: 'resources/styles/main.scss',
    },
  },

  // Font icons
  iconsGlobs: ['./node_modules/mdi-svg/svg/*.svg'],
  iconsFontName: 'icons',
  iconsFontOutput: 'icons/*',
  iconsFontStylesTemplate: 'resources/styles/vendor/icons/_icons.scss.tmpl',
  iconsList: ['information-outline', 'check', 'alert-outline', 'close'],
  // ...
};

// ------------------------------------------------------------------------------------------
// TASK: compile styles
// ------------------------------------------------------------------------------------------
gulp.task('compile-styles', () =>
  merge(Object.keys(config.styles).map((output) => {
    const options = Object.assign({
      compress: config.compressCss,
      icons: false,
      autoprefixer: true,
    }, config.styles[output]);

    // PostCSS plugins
    const plugins = [];
    if (options.autoprefixer) { plugins.push(autoprefixer()); }
    if (options.compress) { plugins.push(cssnano()); }

    // SASS & PostCSS
    return storeRev(
      output,
      merge(
        options.icons ? compileFontIcons() : [],  // <--- include generated SASS code
        gulp.src(options.entrypoint))
          .pipe(plumber(onError))
          .pipe(config.sourcemaps ? sourcemaps.init({ loadMaps: true }) : util.noop())
          .pipe(concat('styles.scss'))
          .pipe(sass({ outputStyle: 'compact', importer: sassTildaImporter }))
          .pipe(postcss(plugins)),
    );
  })));

// -----------------------------------------------------------------------------
// Icon font
// -----------------------------------------------------------------------------
function compileIconFont() {
  const stream = gulp.src(config.iconsGlobs)
    .pipe(filter((file) => {
      // Process only selected icons
      const name = path.basename(file.path, '.svg');
      return config.iconsList.indexOf(name) > -1;
    }))
    // Generate SASS code
    .pipe(iconFontCss({
      fontName: config.iconsFontName,
      fontPath: `../${config.iconsFontOutput.replace('*', '')}`,
      path: config.iconsFontStylesTemplate,
    }))
    // Generate icon font
    .pipe(iconFont({
      fontName: config.iconsFontName,
      formats: ['ttf', 'eot', 'woff', 'woff2'],
      normalize: true,
      fontHeight: 2000,
      log: () => {}, // disable logs
    }));

  const isCss = /\.css$/;
  const style = stream.pipe(filter(file => isCss.test(file.path)));
  const fonts = stream.pipe(filter(file => !isCss.test(file.path)));

  return merge(style, storeRev(config.iconsFontOutput, fonts))
    // Replace @fontface original paths to cache-busted font paths
    .pipe(revReplace({
      replaceInExtensions: ['.css'],
      modifyReved: path.basename,
      modifyUnreved: path.basename,
    }))
    // Return only SASS styles
    .pipe(filter(file => isCss.test(file.path)));
}
```

Create SCSS styles template:
```
// resources/styles/vendor/icons/_icons.scss.tmpl

// This is template file for icons classes and mixin, it's used by gulp
// DON'T @import IT!

$iconsCssClass: "<%= cssClass%>";
$iconsFontName: "<%= fontName %>";
$iconsFontEot: "<%= fontPath %><%= fontName %>.eot";
$iconsFontWoff: "<%= fontPath %><%= fontName %>.woff";
$iconsFontWoff2: "<%= fontPath %><%= fontName %>.woff2";
$iconsFontTTF: "<%= fontPath %><%= fontName %>.ttf";

@font-face {
  font-family: $iconsFontName;
  src: url($iconsFontEot);
  src: url($iconsFontEot + "?#iefix") format("eot"),
  url($iconsFontWoff2) format("woff2"),
  url($iconsFontWoff) format("woff"),
  url($iconsFontTTF) format("truetype");
}

// Common icon styles
// Usage: @include icon-styles
@mixin icon-styles {
  font-family: $iconsFontName;
  font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  font-style: normal;
  font-variant: normal;
  font-weight: normal;
  speak: none;
  text-decoration: none;
  text-transform: none;
}

// Preserve unicode escape
@function unicode($str) {
  @return unquote("\"")+unquote(str-insert($str, "\\", 1))+unquote("\"")
}

// Get icon char
// Usage: icon-char(alert)
@function icon-char($name) {
  $char: "";
<% _.each(glyphs, function(glyph) { %>
  @if $name == <%= glyph.fileName %> {
    $char: unicode("<%= glyph.codePoint %>");
  }<% }); %>
  @return $char;
}

// Common icon styles placeholder
// Usage: @extend %icon-common
%icon-common {
  @include icon-styles;
}

// Icon styles
// Usage: @include icon($name, $insert, $includeCommon)
//   $name     -  icon name
//   $insert   -  before/after
//   $include  -  include common styles
@mixin icon($name, $insert: before, $include: true) {
  &::#{$insert} {
    @if $include {
      @include icon-styles;
    }
    content: icon-char($name);
  }
}

// Usage: <i class="icon icon-alert"></i>
.#{$iconsCssClass}::before {
  @extend %icon-common;
}

<% _.each(glyphs, function(glyph) { %>.#{$iconsCssClass}-<%= glyph.fileName %> {
  @include icon(<%= glyph.fileName %>, before, false);
}
<% }); %>
```

You can create also placeholder file for your IDE:
```scss
// resources/styles/vendor/icons/_icons.scss

// This is placeholder file for icons classes and mixin, it's replaced by gulp
// DON'T @import IT!
// Will be replaced with compiled _icons.scss.tmpl
// It serves for IDEs to not report the missing functions and mixins.
// sass-lint:disable-all

$iconsCssClass: "";
$iconsFontName: "";
$iconsFontEot: "";
$iconsFontWoff: "";
$iconsFontWoff2: "";
$iconsFontTTF: "";

// Common icon styles
// Usage: @include icon-styles
@mixin icon-styles {
  // SEE: _icons.scss.tmpl
}

// Get icon char
// Usage: icon-char(alert)
@function icon-char($name) {
  // SEE: _icons.scss.tmpl
}

// Common icon styles placeholder
// Usage: @extend %icon-common
%icon-common {
  // SEE: _icons.scss.tmpl
}

// Icon styles
// Usage: @include icon($name, $insert, $includeCommon)
//   $name     -  icon name
//   $insert   -  before/after
//   $include  -  include common styles
@mixin icon($name, $insert: before, $include: true) {
  // SEE: _icons.scss.tmpl
}
```

Example of the final CSS (compiled from generated SCSS):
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

/* Follow styles from the SASS entrypoint ... */
```

That allow the use of icons in the same way as [FontAwesome](http://fontawesome.io/examples/#basic):
```html
<i class="icon icon-check"></i>
```

You can also use SASS helpers in your styles:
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