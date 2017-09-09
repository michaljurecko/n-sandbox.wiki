## Introduction

[Read more](https://www.keycdn.com/support/what-is-cache-busting).

Then you want to change the CSS. You need a strategy for breaking the cache and forcing the browser to download a new copy of the asset.

There are various ways to force a browser to download a new version:
* Using *`Last-Modified` header* cause unnecessary [conditional GET request](https://developer.mozilla.org/en-US/docs/Web/HTTP/Conditional_requests) at every load.
* *Query strings* (`styles.css?v=2`) [didn't always work](http://www.stevesouders.com/blog/2008/08/23/revving-filenames-dont-use-querystring). 
* *File renaming* (`styles.2.css`) is the best way (it's used in this project).



