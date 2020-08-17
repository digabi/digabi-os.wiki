# FAQ

## Miten voin testata toimiiko kone Abitissa?

[Katso ohje »](https://www.abitti.fi/fi/ohjeet/abitti-yhteensopivuuden-varmistaminen/)

## Miksi Abitin TI Nspire ei ymmärrä potenssimerkkiä ^?

Linuxissa (ja myös Windowsissa) potenssimerkin ^ syöttämiseen tarvitaan kaksi näppäimenpainallusta:
 * ^ ja välilyönti (toimii Linuxissa ja Windowsissa)
 * ^ ja ^ (toimii Linuxissa)

Tämä johtuu siitä, että suomalaisessa näppäimistössä tällä tavalla muodostetaan sellaisia kirjaimia kuin â ja ô (^+a, ^+o). Merkin ^ syöttäminen noudattaa tätä samaa sääntöä: ensin tarke (diakriittinen merkki) ja sen jälkeen "perusmerkki", joka on "ei mitään" eli välilyönti.

TI on nyt tehnyt Windows-ohjelmaansa tästä oikaisun, joka ei toimi TI:n meille toimittamassa Linuxissa ajettavassa versiossa.

## Opiskelija on liittänyt koneensa langattomaan verkkoon. Miten yhteyden voi katkaista?

Jos Network Managerille (NM) antaa langattoman verkon salasanan tai liittää koneen suojaamattomaan langattomaan verkkoon, NM yrittää liittyä siihen automaattisesti uudelleen ja uudelleen. Tämän voi estää seuraavilla tavoilla:

 1. Liityitkö väärään verkkoon? Liity oikeaan verkkoon.
 1. Pitikö käyttää lankaverkkoa? Jos koneessa on fyysinen lentotilanappi, kokeile sitä. Tämä estää kaikki WiFi-yhteydet.
 1. Pitikö käyttää lankaverkkoa? Kytke WiFi-laite pois päältä:
    1. Paina Alt-F2
    1. Kirjoita esiin tulevaan ikkunaan `nmcli radio wifi off`
    1. Klikkaa "Käynnistä"
 1. Käynnistä kone uudelleen. Bootin jälkeen kone ei enää muista valittuja verkkoja tai salasanoja.
