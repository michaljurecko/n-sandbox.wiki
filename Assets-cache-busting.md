## Introduction

[Page load time](https://blog.hubspot.com/marketing/page-load-time-conversion-rates) is one of the parameters that significantly affects website [conversion rates](https://www.nngroup.com/articles/conversion-rates/).

One way to speed up page loading is to properly set up caching.

Files that are often changed or dynamically generated should have a reasonably short [expiration](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Expires).
Static files such as scripts, styles and images should have a long expiration.

What if you change the background color on your site? You wait a year to the expiration of the old files and change take effect? No. You need a strategy for breaking the cache and forcing the browser to download a new copy of the asset. [Read more](https://www.keycdn.com/support/what-is-cache-busting).

**Cache busting strategies**
* *`Last-Modified`, `ETag` headers* cause unnecessary [conditional GET request](https://developer.mozilla.org/en-US/docs/Web/HTTP/Conditional_requests) at every load.
* *Query strings* (`styles.css?v=2`) [didn't always work](http://www.stevesouders.com/blog/2008/08/23/revving-filenames-dont-use-querystring). 
* *File renaming* (`styles.2.css`) is the best way (therefore is used in this project).

### Set long expiration

Cache busting works properly if you set a long expiration for static files.

In this case, the browser will only load them for the first time.  
If the file changes, its name changes also, and the browser reads the new file.

You can check configuration of your web server using [this web tool](https://www.giftofspeed.com/cache-checker).

**[Nginx](https://serverfault.com/questions/23157/setting-expires-headers-for-static-content-served-from-nginx)**

```
location ~* \.(?:js|css)$ {
    expires max;
    add_header Pragma public;
    add_header Cache-Control "public";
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


