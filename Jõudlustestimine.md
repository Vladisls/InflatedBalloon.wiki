# Jõudlustestid

***

**Kasutatud tarkvara:** HttpRider

***

## Sissejuhatus

Jõudlustestide sooritamiseks kasutasime tarkvara HttpRider, mis tundus olevat üks vähestest tasuta võimalikest rakendustest, mis lubas korraga 20 testi sooritada.

HttpRideri jõudlustesti protseduur oli lihtne - esmalt tuli liikuda leheküljele, valida HttpRider-i tarkvaras nupp 'Start Recording' ning käia läbi leheküljel funktsioonid. Seejärel sooritati testid, 20 kasutajaga korraga ning kuvati tulemused.

***

## Salvestamine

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

## Analüüs

Nagu näha tulemuste pildilt katsetati erinevaid POST ja GET meetoteid, millest kõigi tulemused peale ühe olid OK. Ainus, mis andis NotFound tulemuse on teada viga seoses offline toe ehitusega ning see on meie lehe puhul veel arendusjärgus tegevus. 

Parima tulemuse sai valdavalt alla hääletamine, mille kiirus oli kõigist teistest vähemalt kaks korda parem. Kehveim tulemus ilmnes olevat välja logimisel ning teine halvim oli sisse logimine. See on ka loomulik kuna need tegevused on kindlasti kõige resursinõudvamad tegevused meie leheküljel, sest see on üks neist tegevusest mis täies osas kasutab MVC (_model-view-controller_) mudelit - luuakse ühendus andmebaasiga, muudetakse sessiooni ning leheküljel kuvatakse rohkem infot.

