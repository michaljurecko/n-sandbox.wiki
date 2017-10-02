* [Introduction](#introduction)
* [Usage in the Gulp](#usage-in-the-gulp)
* [Usage in the Latte](#usage-in-the-latte)
* [FAQ](#faq)

## Introduction

[Page load time](https://blog.hubspot.com/marketing/page-load-time-conversion-rates) significantly affects website [conversion rates](https://www.nngroup.com/articles/conversion-rates/).

One way to speed up page loading is to properly set up HTTP caching.

Files that are often changed or dynamically generated should have a reasonably short [expiration](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Expires).  
Static files such as scripts, styles and images should have a long expiration.

But what if you want to change the background on your site?  
Will you wait for a year to expire old styles? No.  
You need a strategy for breaking the cache ([read more](https://www.keycdn.com/support/what-is-cache-busting)).

**Cache busting strategies**
* *`Last-Modified`, `ETag` headers* cause unnecessary [conditional GET request](https://developer.mozilla.org/en-US/docs/Web/HTTP/Conditional_requests) at every load.
* *Query strings* (`styles.css?v=2`) [didn't always work](http://www.stevesouders.com/blog/2008/08/23/revving-filenames-dont-use-querystring). 
* ***File renaming*** (`styles.2.css`) is the best way (therefore is used in this project).

### Set long expiration

Cache busting works properly if you set a long expiration for static files.

In this case, the browser will only load them for the first time.  
If the file changes, its name changes also, and the browser reads the new file.

You can check configuration of your web server using [this web tool](https://www.giftofspeed.com/cache-checker).

**[Nginx](https://serverfault.com/questions/23157/setting-expires-headers-for-static-content-served-from-nginx)**

```
location ~* \.(?:js|css)$ {
    expires max;
}
```

**[Apache](https://webmasters.stackexchange.com/questions/5265/how-do-i-set-expiration-headers-for-css-js-and-images)**

```
<IfModule mod_expires.c>
    ExpiresActive On
    ExpiresByType text/javascript "access plus 356 days"
    ExpiresByType text/css "access plus 356 days"
</IfModule>
```

## Usage in the [Gulp](https://github.com/webrouse/n-sandbox/wiki/Gulp)

**`storeRev(destination)` function**
* Is defined in the [gulpfile.babel.js](https://github.com/webrouse/n-sandbox/blob/master/gulpfile.babel.js).
* **Is helper function for storing files** from `stream` to unique paths,  based on their content.
* **Can be safely used in concurrent tasks.**
* Is replacement for `gulp.dest`.
* First, it renames files according `destination`.
* Replaces optional `*` in `destination` with the file basename.
* Adds the revision (content hash, eg. `2f2e02028d`) to filename.
* Also renames sourcemaps and references to them.
* Stores files using `{config.publicDir}/{config.buildDir}` (see [configuration](https://github.com/webrouse/n-sandbox/wiki/Gulp#configuration))  
as the root directory.
* Displays the [size](https://www.npmjs.com/search?q=gulp-size) of saved files.
* **After successfully writing, path is stored to the [revision manifest](https://github.com/webrouse/n-asset-macro#revision-manifest).**
* Returns a stream of revisioned files.

### Example

```javascript
gulp.src(options.entrypoint)
  .pipe(concat('example.scss'))
  .pipe(sass())
  .pipe(postcss(plugins))
  .pipe(storeRev('css/front-*'));
``` 

The above code stores output to `www/build/css/front-example.<hash>.css`.

After the file is successfully written, the record is added to `build/manifest.json`:
```json
{
  "build/css/front-example.css": "build/css/front-example.<hash>.css"
}
```

If the same key already exists in manifest, it's replaced and **the old file is deleted**.

Look into [gulpfile.babel.js](https://github.com/webrouse/n-sandbox/blob/master/gulpfile.babel.js) for other examples of the `storeRev` usage.

## Usage in the [Latte](https://latte.nette.org)

**[Asset macro](https://github.com/webrouse/n-asset-macro) finds asset in [revision manifest](https://github.com/webrouse/n-asset-macro#revision-manifest) (`build/manifest.json`) and returns path.**

Template:
```latte
{* app/modules/Front/templates/@layout.latte *}

<!-- Icons -->
<!--[if IE]><link rel="shortcut icon" href="{asset build/icons/favicon.ico}"><![endif]-->
<link rel="icon" type="image/png" href="{asset build/icons/favicon.png}">
<link rel="apple-touch-icon" href="{asset build/icons/apple.png}">

<!-- CSS & JS -->
<link rel="stylesheet" href="{asset build/css/app.css}">
<script src="{asset build/js/app.js}" defer></script>
<script src="{asset build/js/locales/$locale.js}" defer></script>
```

Example of HTML output:
```html
<!-- Icons -->
<!--[if IE]><link rel="shortcut icon" href="/build/icons/favicon.e5857826b1.ico"><![endif]-->
<link rel="icon" type="image/png" href="/build/icons/favicon.7e15c133a3.png">
<link rel="apple-touch-icon" href="/build/icons/apple.05955644a5.png">

<!-- CSS & JS -->
<link rel="stylesheet" href="/build/css/app.8781994e37.css">
<script src="/build/js/app.f8ef88ebaa.js" defer></script>
<script src="/build/js/locales/en.2f2e02028d.js" defer></script>
```

## FAQ

*No questions.*

If you have a question, suggestion or problem to create [issue](https://github.com/webrouse/n-sandbox/issues).

