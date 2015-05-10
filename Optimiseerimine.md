# Optimiseerimine 

***

## Google PageSpeed

Google PageSpeedi test andis meie leheküljele hinnanguks 75/100

![Google PageSpeed Image](http://www.upload.ee/image/4716606/PS.PNG)

## Lahendus

### Leverage browser caching

_Setting an expiry date or a maximum age in the HTTP headers for static resources instructs the browser to load previously downloaded resources from local disk rather than over the network._

Ehk siis selleks, et seda teha tuleks muuta .htaccess faili lisades sinna read:

    <IfModule mod_expires.c>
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
    </IfModule>


### Minify CSS & HTML

Google PageSpeed soovitab muuta koodi CSSis ja HTMLis kompaktsemaks. Selle jaoks on PageSpeedil ideaalne lahendus - ta laseb sul juba kompaktseks tehtud versiooni sinu koodist otse alla laadida.

### Enable Compression

Google PageSpeed soovitab teha käsk "deflate"t osadele JavaScripti ning .css failidele. Sellega saame vähendada 152kb ehk ligi 80%. 

Selleks tuleb .htaccessi lisada järgnev rida:

    <filesMatch ".(css|js|x?html?|php)$">
    SetOutputFilter DEFLATE
    </filesMatch>


### Eliminate render-blocking Javascript and CSS in above-the-fold content

See on ka tore peatükk meie vajalikest nõuetest ent seda hetkel me parandama ei hakka, sest meie lehekülg on ehitatud sellele, et kogu content jookseks tab-idel mis kasutavad javascripti. See ei ole kindlasti ideaalne lahendus ning kaotame hiljem selle pealt puntki ent siin seda tegema ei hakka.

## Kui nüüd sai optimeeritud..

 ![Optimiseeritud](http://www.upload.ee/image/4716856/newthing.PNG)

Optimiseerimise tulemusena saime puntkiskaalale 89/100 varasema 75/100, mis on 14% tõus ning peaks olema piisavalt korralik arvestades seda, et javascripti tugi jäi hetkel muutmata ning HTML-i ei muudetud kompaktsemaks (kuna optimeerimise ajal tegime HTML-iga paralleelselt tööd ei tahtnud andmeid kaotada).