## Introduction

[Page load time](https://blog.hubspot.com/marketing/page-load-time-conversion-rates) significantly affects website [conversion rates](https://www.nngroup.com/articles/conversion-rates/).

One way to speed up page loading is to properly set up caching.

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

## Usage in the project

### Usage in the [Gulp](https://github.com/webrouse/n-sandbox/wiki/Gulp) (`storeRev` function)

The revision (content hash, eg. `2f2e02028d`) is added to the asset filename before it's stored. 

This functionality is provided by the `storeRev(destination, stream)` function.  
Its first parameter is the `destination` where the `stream`,  
which is the second parameter, is stored.  

The function is using variables `{config.publicDir}/{config.buildDir}` from the [configuration](https://github.com/webrouse/n-sandbox/wiki/Gulp#configuration) as the root of all stored files.

The return value of the function is the stream of revisioned files.  
The function also store assets revisions to the revision manifest (see below).

**For example**, a call:
```javascript
storeRev('js/lib-*', stream)
``` 

returns a new stream that stores `example.js` from `stream` as `www/build/js/lib-example.2f2e02028d.js`.

After the file is successfully written, the record is added to `build/manifest.json`:
```json
{
  "build/js/lib-example.js": "build/js/lib-example.2f2e02028d.js"
}
```

If the same key already existed in manifest, it's replaced and the old file is deleted.

Example gulp task:
```javascript
gulp.task('foo', () => {
  const stream = gulp.src(...).pipe(...); // some stream with one or more files
  return storeRev('foo/prefix-*', stream); // '*' is replaced by file basename
});
```

Example of generated `www/build/manifest.json`:
```json
{
  "build/css/app.css": "build/css/app.8781994e37.css",
  "build/favicon/apple.png": "build/favicon/apple.05955644a5.png",
  "build/favicon/favicon.ico": "build/favicon/favicon.e5857826b1.ico",
  "build/favicon/favicon.png": "build/favicon/favicon.7e15c133a3.png",
  "build/icons/icons.eot": "build/icons/icons.cafbf0a32c.eot",
  "build/icons/icons.ttf": "build/icons/icons.939cc07c6f.ttf",
  "build/icons/icons.woff": "build/icons/icons.1373fbf9cd.woff",
  "build/icons/icons.woff2": "build/icons/icons.1da353ce8c.woff2",
  "build/js/app.js": "build/js/app.f8ef88ebaa.js",
  "build/js/locales/cs.js": "build/js/locales/cs.d63500b0ab.js",
  "build/js/locales/en.js": "build/js/locales/en.2f2e02028d.js",
  "build/js/locales/sk.js": "build/js/locales/sk.08d5325d9b.js"
}
```

### Usage in the [Latte](https://latte.nette.org)

**[Asset macro](https://github.com/webrouse/n-asset-macro)  finds asset in [revision manifest](https://github.com/webrouse/n-asset-macro#revision-manifest) and returns path**
```latte
{cache "assets-$locale", if => !$debugMode}
<!-- Icons -->
<!--[if IE]><link rel="shortcut icon" href="{asset build/favicon/favicon.ico}"><![endif]-->
<link rel="icon" type="image/png" href="{asset build/favicon/favicon.png}">
<link rel="apple-touch-icon" href="{asset build/favicon/apple.png}">

<!-- CSS & JS -->
<link rel="stylesheet" href="{asset build/css/app.css}">
<script src="{asset build/js/app.js}" defer></script>
<script src="{asset build/js/locales/$locale.js}" defer></script>
{/cache}
```

Example of HTML output:
```html
<!-- Icons -->
<!--[if IE]><link rel="shortcut icon" href="/build/favicon/favicon.e5857826b1.ico"><![endif]-->
<link rel="icon" type="image/png" href="/build/favicon/favicon.7e15c133a3.png">
<link rel="apple-touch-icon" href="/build/favicon/apple.05955644a5.png">

<!-- CSS & JS -->
<link rel="stylesheet" href="/build/css/app.8781994e37.css">
<script src="/build/js/app.f8ef88ebaa.js" defer></script>
<script src="/build/js/locales/en.2f2e02028d.js" defer></script>
```


