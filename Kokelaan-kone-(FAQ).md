# FAQ

## Miten voin testata toimiiko kone Abitissa?

Voit tehdä osan testeistä kotona ilman tutkintoverkkoa. Täydellinen testi vaatii tutkintoverkon.

 1. Tee itsellesi kokelaan Abitti-tikku. Löydät ohjeet [Abitti.fi-sivustolta](https://www.abitti.fi/fi/ohjeet/usb-tikun-kirjoittaminen/).
 1. Käynnistä tietokoneesi kirjoittamaltasi muistitikulta. Löydät ohjeita tähän [Abitti.fi:stä](https://www.abitti.fi/fi/ohjeet/tietokoneen-kaynnistaminen-usb-muistilta/). Ohjeita löytyy myös [muualta internetistä](https://www.abitti.fi/muiden-osapuolten-abitti-palveluita/).
 1. Käynnistyykö kone graafiseen käyttöliittymään? Sinun tulisi nähdä selain, jonka päällä on äänitesti. Jos näin ei tapahdu, kokeile kaikki käynnistysvaihtoehdot (eri latinankieliset alkuaineet). Jos mikään ei käynnistä konetta, ei koneen näytönohjaimelle ole tukea tämänhetkisessä Abitti-versiossa.
 1. Toimiiko koneen sisäinen hiiri/kosketuslevy? Jos ei toimi, voit käyttää USB-liitäntäistä hiirtä. Ylioppilaskokeessa saa käyttää vain langallista hiirtä.
 1. Toimiiko koneen näppäimistö? Avaa vasemmasta ylänurkasta jokin kirjoitusohjelma (esim. LibreOffice Writer). Teoriassa voit käyttää USB-liitäntäistä erillistä näppäimistöä, mutta se tekee koneen käytöstä jo todella hankalaa.
 1. Toimivatko äänet? Sen testaamiseksi käynnistetään äänitesti, jonka tunnistat isokokoisesta play-painikkeesta. Jos koneen oma äänikortti ei toimi, voit käyttää USB-liitäntäisiä kuulokkeita.

Tämän lisäksi on testattava vielä koneen verkkolaitteiden toimivuus. Monen lukion kurssikokeissa käytetään langatonta verkkoa. Ylioppilaskokeissa käytetään lähes kaikissa lukioissa lankaverkkoa. Verkon täydellinen testaus vaatii tutkintoverkon ja koetilan palvelimen.

 * Klikkaa näytön oikeassa ylänurkassa olevaa maapalloa, jossa on punainen ruksi. Näetkö tilaan kuuluvat langattomat verkot? Pystytkö syöttämään verkon salasanan. Jos nämä onnistuvat, langaton verkko todennäköisesti toimii.
 * Lankaverkon toimintaa ei voi testata ilman tutkintoverkkoa ja koetilan palvelinta.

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
