# Optimiseerimine 

***

## Google PageSpeed

Google PageSpeedi test andis meie leheküljele hinnanguks 75/100

![Google PageSpeed Image](http://www.upload.ee/image/4716606/PS.PNG)

## Lahendus

### Leverage browser caching

_Setting an expiry date or a maximum age in the HTTP headers for static resources instructs the browser to load previously downloaded resources from local disk rather than over the network._

Ehk siis selleks, et seda teha tuleks muuta .htaccess faili lisades sinna read:

`<IfModule mod_expires.c> 
ExpiresActive On
ExpiresByType image/jpg "access 1 year"
ExpiresByType image/jpeg "access 1 year"
ExpiresByType image/gif "access 1 year"
ExpiresByType image/png "access 1 year"
ExpiresByType text/css "access 1 month"
ExpiresByType text/html "access 1 month"
ExpiresByType application/pdf "access 1 month"
ExpiresByType text/x-javascript "access 1 month"
ExpiresByType application/x-shockwave-flash "access 1 month"
ExpiresByType image/x-icon "access 1 year"
ExpiresDefault "access 1 month"
</IfModule>`


### Minify CSS 

### Minify HTML

### Enable Compression

### Eliminate render-blocking Javascript and CSS in above-the-fold content