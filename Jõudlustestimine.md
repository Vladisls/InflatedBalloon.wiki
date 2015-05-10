# Jõudlustestid

***

**Kasutatud tarkvara:** HttpRider, LoadImpact (Veebipõhine)

***

## Sissejuhatus

Jõudlustestide sooritamiseks kasutasime tarkvara HttpRider, mis tundus olevat üks vähestest tasuta võimalikest rakendustest, mis lubas korraga 20 testi sooritada. Lisaks kasutasime ka veebipõhist, LoadImpactit.

HttpRideri jõudlustesti protseduur oli lihtne - esmalt tuli liikuda leheküljele, valida HttpRider-i tarkvaras nupp 'Start Recording' ning käia läbi leheküljel funktsioonid. Seejärel sooritati testid, 20 kasutajaga korraga ning kuvati tulemused. HttpRideri puhul on oluline märkida, et kõik testid sooritati Londoni veebiserverist.

Loadimpacti jõudlustesti protseduur oli veel lihtsam - tuli sisestada lehekülje aadress (http://eida.st/ib) ning seejärel tehti 20 useriga test koheselt ära. LoadImpacti puhul tuleks mainida, et jätsime sisse ka cssi ning javascripti kontrolli ning Loadimpact võimaldas teha n.ö _World_ testi mis katsetas erinevaid serverid üle maailma ning andis maailmapildi raames tulemuse, mitte ainult ühe serveri puhul.

***

## Salvestamine HttpRideris

Liikumine oli lihtne:

1. Leheküljel külastati kõiki tab-e mitteloginud kasutajana
2. Leheküljel logiti sisse
3. Leheküljel külastati kõiki tab-e logitud kasutajana
4. Hääletus, ühel hääletusel hääletasin poolt, teisel vastu
5. Välja logimine
6. Registreerimine

Nüüd jooksutati seda tegevust nii nagu seda teeks 20 inimest korraga.

***

## Tulemused

![httpriderresults](http://www.upload.ee/image/4715760/httptwo.PNG)
_Pilt 1: HttpRider-i tulemused_

![LoadImpactS1](http://www.upload.ee/image/4717095/ennetesti.PNG)
_Pilt 2: LoadImpacti tulemused lehtede vaates_



## Analüüs

Pilt number üks kajastab tulemust, kus katsetati erinevaid POST ja GET meetoteid, millest kõigi tulemused peale ühe olid OK. Ainus, mis andis NotFound tulemuse on teada viga seoses offline toe ehitusega ning see on meie lehe puhul veel arendusjärgus tegevus. 

Kui esmapilgul tundus jõudlustestide jooksutamine üsna lihtne tegevus siis pikema vaatluse tulemusena selgus, et see on üsna aeganõudev ning pikk ettevõtmine. Nimelt juba testide jooksutamine võtab päris palju aega ära erinevalt automaattestidest, kus reaalselt testi käigus sa konkreetselt näed ka kuidas testimisprotsess käib. Jõudlustestide puhul saab tegeleda vaid kogutud andmetega.

Esmalt tuleks kindlasti ära mainida lisaks veel, et vaatlusest jäi välja css, javascript ja kõiksugused pildid. Kogu testimise tegime ära PHP meetodeid kasutades, kuna otseselt ülesanne ei püstitanud kirjeldust, et mida vaja ning mida mitte testida on, seega leidsime, et PHP võiks olla piisav mida katsetada.

Parima tulemuse sai valdavalt alla hääletamine, mille kiirus oli kõigist teistest vähemalt kaks korda parem. Seda kindlasti põhjustab ka see, et hääletamine on väga hästi osadeks jaotunud ning hääletamise tegevuses suurema töö teeb ära javascript ning PHP osa on vaid minimaalne.

Keskmise tulemuse saavutas ootuspäraselt lehekülje esialgne kuvamine ning registreerimine. Huvitav fenomen antud testi puhul ilmnes, et ülesse hääletamine võttis tunduvalt kauem aega kui alla hääletamine. See võis olla tingitud ka sellest, et kuna salvestamisel oli mul juba alla oli eelmise testi kägius hääletatud ent ülesse jäi hääletamata.

Kehveim tulemus ilmnes olevat välja logimisel ning teine halvim oli sisse logimine. See on ka loomulik kuna need tegevused on kindlasti kõige resursinõudvamad tegevused meie leheküljel, sest see on üks neist tegevusest mis täies osas kasutab MVC (_model-view-controller_) mudelit - luuakse ühendus andmebaasiga, muudetakse sessiooni ning leheküljel kuvatakse rohkem infot.

Pilt number kaks ja number kolm on tehtud LoadImpacti veebiteenust kasutades.

Erinevalt HttpRiderist, kus valisime Londoni serveri asukohaks kasutas LoadImpact erinevaid serverid üle maailma. Sellest tingituna saime ka halvemad testimise tulemused, sest katsetades Brasiilia serveriga ongi ühendus Eesti serverisse aeglasem. Lisaks sellele kasutasime LoadImpacti puhul ka .js ja .css failide testimist erinevalt HttpRiderist, kus me testisime vaid PHP koodi.

Kõige suuremaks proovikiviks oli loomulikult lehekülje enda laadimine esialgu, mis võttis keskmiselt kõige kauem aega. Järgmisena võttis palju aega bootstrap-min.css faili laadimine. See on samas ka loomulik, sest bootstrap on väga dünaamiline ning see css fail sisaldab endas väga palju erinevaid elemente ning on väga pikk.

Nagu näha pilt kahelt, tuleb ka siin testis välja see, et lähedal oleva serveri kaudu tehtud ühendused on kiiremad, kui kaugemal (Dublinist on paljud ühendused) ning see test andis parima tulemuse voting.js laadimisele. 

## Optimiseerimine

Optimiseerimine on ka üks vajalikest punktidest ning selle jaoks tegime lausa oma Wiki lehekülje, sellest loe [siit](https://github.com/Vladisls/InflatedBalloon/wiki/Optimiseerimine)

## Tulemused peale optimiseerimist

Kuna meile meeldis rohkem rakendus LoadImpact otsustasime ühiselt, et teeme peale optimeerimist testid ka vaid LoadImpactis.

![LoadImpactS1](http://www.upload.ee/image/4716564/l1one.PNG)
_Pilt 3: LoadImpacti tulemused lehe vaates_
![LoadImpactS2](http://www.upload.ee/image/4716566/l1two.PNG)
_Pilt 4: LoadImpacti tulemused graafiku vaates_

Nagu näha muutusid kõik tulemused optimiseerimise tulemusena tunduvalt paremaks. 
