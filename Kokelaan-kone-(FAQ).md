# FAQ

## Miten voin testata toimiiko kone Abitissa?

[Katso ohje »](https://www.abitti.fi/fi/ohjeet/abitti-yhteensopivuuden-varmistaminen/)

## Miksi Abitin TI Nspire ei ymmärrä potenssimerkkiä ^?

Linuxissa (ja myös Windowsissa) potenssimerkin ^ syöttämiseen tarvitaan kaksi näppäimenpainallusta:
 * ^ ja välilyönti (toimii Linuxissa ja Windowsissa)
 * ^ ja ^ (toimii Linuxissa)

Tämä johtuu siitä, että suomalaisessa näppäimistössä tällä tavalla muodostetaan sellaisia kirjaimia kuin â ja ô (^+a, ^+o). Merkin ^ syöttäminen noudattaa tätä samaa sääntöä: ensin tarke (diakriittinen merkki) ja sen jälkeen "perusmerkki", joka on "ei mitään" eli välilyönti.

TI on nyt tehnyt Windows-ohjelmaansa tästä oikaisun, joka ei toimi TI:n meille toimittamassa Linuxissa ajettavassa versiossa.

## Miksi opiskelijan koneessa ei näytetä kelloa?

Abitti on tehty ylioppilaskokeen koejärjestelmäksi. Ylioppilaskokeen järjestämistä koskevat määräykset edellyttävät, että koetilassa on kaikille näkyvä kello. Ylioppilaskoepäivinä kokelaiden koneilla olevan kellon pitäisi olla täysin samassa ajassa tämän fyysisen kellon kanssa, jotta ei tulisi epätietoisuutta siitä, kumpaa kelloa käytetään koeajan mittaamiseen.

Jos koetilanteessa siirryttäisiin vain koneella olevaan kellonaikaan, pitäisi jokaisen koetilan palvelimen kellon asettua täysin automaattisesti oikeaksi. Näin ajan mittaamisessa ei olisi mahdollisuutta inhimillisille erehdyksille, jotka johtaisivat hallinnollisesti hankaliin riitoihin. Automaattinen kellonajan asetus vaatisi internet-yhteyttä.

Kokelaan kannalta hyödyllisin ominaisuus ei ehkä olisikaan kellonaika, vaan jäljellä olevan koeajan näkyminen. Tämä helpottaa tilannetta, koska absoluuttisesti oikeaa kellonaikaa ei edes tarvittaisi. Toisaalta se vaatisi mahdollisuutta syöttää koeaika, joka lähtisi kulumaan kokeen alkamishetkestä. Lisäksi olisi otava mahdollisuus syöttää erityisjärjestelypäätösten mukaisia lisäaikoja sekä kokeen aikana esimerkiksi teknisistä ongelmista annettavia lisäaikoja yksittäisille kokelaille tai koko ryhmälle. Vasta tällöin jäljellä oleva koeaika vastaisi todellisuutta. Tämä sekä valvojien että kokelaiden kannalta hyödyllinen ominaisuus ei ole vielä menestynyt kehittämistyön priorisoinnissa.

On ehdotettu, että voisiko kellonaika näkyä vain Abitti-kokeissa, jossa seinäkelloja ei välttämättä ole saatavilla. Silloin opiskelijat odottaisivat vastaavaa ominaisuutta myös ylioppilaskokeelta. Abitti on nimenomaan harjoitteluympäristö, jonka on vastattava käyttöliittymältään ja toiminnoiltaan ylioppilaskoetta.

## Opiskelija on liittänyt koneensa langattomaan verkkoon. Miten yhteyden voi katkaista?

Jos Network Managerille (NM) antaa langattoman verkon salasanan tai liittää koneen suojaamattomaan langattomaan verkkoon, NM yrittää liittyä siihen automaattisesti uudelleen ja uudelleen. Tämän voi estää seuraavilla tavoilla:

 1. Liityitkö väärään verkkoon? Liity oikeaan verkkoon.
 1. Pitikö käyttää lankaverkkoa? Jos koneessa on fyysinen lentotilanappi, kokeile sitä. Tämä estää kaikki WiFi-yhteydet.
 1. Pitikö käyttää lankaverkkoa? Kytke WiFi-laite pois päältä:
    1. Paina Alt-F2
    1. Kirjoita esiin tulevaan ikkunaan `nmcli radio wifi off`
    1. Klikkaa "Käynnistä"
 1. Käynnistä kone uudelleen. Bootin jälkeen kone ei enää muista valittuja verkkoja tai salasanoja.

## Kone ei käynnisty Abitti-tikulta vaan sanoo "Selected boot image did not authenticate"

Kokeile kytkeä koneen BIOS/UEFI/SecureBoot-asetuksista päälle varmenne `MS UEFI CA`.