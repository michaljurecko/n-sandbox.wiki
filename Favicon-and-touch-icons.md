* [Introduction](#introduction)
  * [Which icons are needed?](#which-icons-are-needed)
  * [References in HTML](#references-in-html)
* [Gulp task](#gulp-task)
  * [Configuration](#configuration)
* [FAQ](#faq)

## Introduction

**There are several ways how to define page icon**
* [Favicon](https://www.w3.org/2005/10/howto-favicon) 
  * Icon for web browsers used in shorcut, tab, bookmark, ...
  * The oldest but still used method.
* [Apple touch icon](https://realfavicongenerator.net/blog/apple-touch-icon-the-good-the-bad-the-ugly/)
  * Icon for Apple devices.
  * Often supported by other manufacturers (Android, smart TVs, ...).
* [Icon for Windows tiles (Metro UI)](https://www.hanselman.com/blog/MakeAWindows81PinnedLiveTileForYOURWebsiteInMinutes.aspx)

### Which icons are needed?

There are various [online](https://realfavicongenerator.net/) / [offline](https://www.npmjs.com/package/gulp-favicons) icons generators.

Less is more in this case. A few files can cover all common cases.

**Icons needed for a common website (or application)**
  * **`favicon.ico`**
    * A set of `16x16`, `32x32` and `48x48` sizes in one file.
    * Stored in document root, default location, [useful for non-HTML content](https://stackoverflow.com/questions/21359342/is-putting-your-favicon-ico-file-in-a-non-root-path-a-bad-idea).
    * Referenced in HTML with  `<!--[if IE]><link rel="shortcut icon" ` for [IE < 11](https://stackoverflow.com/questions/16943609/which-versions-of-ie-support-png-favicons).
  * **`favicon.png`**
    * Referenced in HTML with `<link rel="icon" type="image/png" ` for normal browsers.
    * Size `192x192` is enough for all uses.
  * **`apple.png`**
    * Referenced in HTML with `<link rel="apple-touch-icon" ` for touch devices.
    * One high-resolution icon `180x180`, [this is how Apple does it](http://www.apple.com/apple-touch-icon.png).
    * Devices with smaller screens automatically resize the icon.

**Windows tile icons (pinned website)**
  * You probably won't need it. Will be it useful for your users?
  * [gulp-favicons](https://www.npmjs.com/package/gulp-favicons) can be used to generate `browserconfig.xml` and icon set.

### References in HTML

Template:
```latte
{* app/modules/Front/templates/@layout.latte *}

<!-- Icons -->
<!--[if IE]><link rel="shortcut icon" href="{asset build/favicon/favicon.ico}"><![endif]-->
<link rel="icon" type="image/png" href="{asset build/favicon/favicon.png}">
<link rel="apple-touch-icon" href="{asset build/favicon/apple.png}">
```

Example of HTML output:
```html
<!-- Icons -->
<!--[if IE]><link rel="shortcut icon" href="/build/favicon/favicon.e5857826b1.ico"><![endif]-->
<link rel="icon" type="image/png" href="/build/favicon/favicon.7e15c133a3.png">
<link rel="apple-touch-icon" href="/build/favicon/apple.05955644a5.png">
```

## Gulp task

Task `favicon` generates favicons and touch icon from the [source SVG icon](https://github.com/webrouse/n-sandbox/blob/master/resources/graphic/favicon.svg).

![output: gulp favicon](https://raw.githubusercontent.com/webrouse/n-sandbox/docs-images/gulp/favicon.png)

### Configuration

* **faviconPath** *(string)*  
  The path to the source SVG icon.  
  Default: `./resources/graphic/favicon.svg`
* **faviconOutput** *(string)*  
  Output path.  
  Default: `favicon/*`

## FAQ

*No questions.*

If you have a question, suggestion or problem, create a [issue](https://github.com/webrouse/n-sandbox/issues).