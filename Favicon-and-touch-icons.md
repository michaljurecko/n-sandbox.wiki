## Introduction

* [Favicon](https://www.w3.org/2005/10/howto-favicon) 
  * Icon for web browsers used in shorcut, tab, bookmark, ...
  * The oldest but still used method.
* [Apple touch icon](https://realfavicongenerator.net/blog/apple-touch-icon-the-good-the-bad-the-ugly/)
  * Icon for Apple devices.
  * Often supported by other manufacturers (Android, smart TVs, ...).

### Which icons are needed?

There are various generators ([online](https://realfavicongenerator.net/)/[offline](https://www.npmjs.com/package/gulp-favicons)) that allow you to generate a large number of icons for different platforms.

**A common website (or application) probably needs a lot less icons:**
  * `favicon.ico` 
    * in document root, [useful for non-HTML content](https://stackoverflow.com/questions/21359342/is-putting-your-favicon-ico-file-in-a-non-root-path-a-bad-idea)
    * referenced with  `<!--[if IE]><link rel="shortcut icon" ...` for [IE < 11](https://stackoverflow.com/questions/16943609/which-versions-of-ie-support-png-favicons)
  * `favicon.png` 
    * referenced with `<link rel="icon" type="image/png" ...` for normal browsers

Gulp task `favicon` generates favicon and touch icons from 