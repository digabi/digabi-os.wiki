# Kuormitustestaus - taustatietoja

Tämä tekninen dokumentti kertoo taustatietoja [koetilan palvelimen kuormitustetauksesta](https://www.ylioppilastutkinto.fi/ylioppilastutkinto/digitaalinen-ylioppilastutkinto/koetilan-palvelimen-kuormitustestaus).

## Lisätietoja verkko/nätet -ikkunan sarakkeista

* `I/O: X %`: Levyoperaatioiden odotteluun kuluva osuus. Ks. `top` ja yläosasta `wa` (IO-wait).

* `Tall.: X kpl ( Y / s)`: Kuormitustestikokeen jokainen simuloitu kokelas lähettää palvelimelle vastauspäivityksen kahden sekunnin välein. Koska tallentaminenkin kestää jonkin aikaa, 100 kokelasta tuottaa käytännössä n. 48 tallennusta sekunnissa, eli n. 2880 tallennusta minuutissa. Raportoidut määrät voivat vaihdella 1-2% ilman että niihin tarvitsee reagoida.

* `x̄ A ms ( B - C)`: Vaihteluvälin maksimiarvon (C) kasvu kertoo siitä, että palvelin ei pysty palvelemaan kaikkia kokelaita. Jos käytät kuormatestausta Abitti-verkon testaamiseen, huomioi, että langattomien verkkojen luonteesta johtuen vasteaikojen vaihteluväli voi niissä olla suurempi kuin langallisissa verkoissa.

* `CPU X%`: Tämä on nimenomaan virtuaalikoneen havaitseman prosessorin kuorma. Jos kuorma on jatkuvasti korkea (yli 70%), tutki isäntäkoneen prosessorikuormaa. Mikäli tämä ei nouse vastaavasti, kytke prosessorin virransäästöasetukset pois päältä.

* `Ulk. lait. X`: Virtuaalinen palvelin näyttäytyy verkon ulkopuolisena laitteena, joten jos verkossa käytetään virtuaalipalvelinta ja varapalvelinta, voi ulkopuolisten laitteiden määrä näkyä lkm 2. Lisäksi jotkut kytkinlaitteet saattavat näkyä ulkopuolisina laitteina. Tämän määrän saat helpoimmin selville kun ajat kuormitustestausta verkossa, jossa tiedät, että ulkopuolisia laitteita ei ole.

* `X/Y Mbps`: Jos kuormitustestausta on tehty tarpeeksi suurella kokelasmäärällä (150 tai enemmän), niin käytännössä jälkimmäisen luvun maksimilukemasta voi päätellä myös verkon tai palvelimen tiedonsiirron kapasiteettia: esim. 100Mbps verkossa ei lukema koskaan nouse
yli n. 110Mbps:n, kun taas 1Gbps verkossa pitäisi esiintyä selkeästi suurempia lukuja.

  Varapalvelimen alkusynkronoinnin aikana jälkimmäisen lukeman pitäisi nousta selvästi yli 110Mbps:n.

  Olennaisinta tulkinnan kannalta on, että jälkimmäinen kauttaviivan jälkeinen luku on purskeinen. Videoiden lataus käynnistetään 4 minuutin välein, ja hyvin toimivassa koeverkossa niiden pitäisi latautua reilussa minuutissa, eli luvun pitää välillä päätyä selvästi alempaan lukemaan.

  Luku sisältää myös varapalvelimen jatkuvan synkronoinnin aiheuttaman verkkoliikenteen: siksi luku ei kuormatestin aikana koskaan laske 0:aan asti videolatauspurskeiden välissäkään. Varapalvelimen jatkuvan synkronoinnin aiheuttaman verkkoliikenteen määrä on myös vaihtelevaa ja riippuu simuloitujen kokelaiden määrästä. 100 simuloidulla kokelaalla vaihtelua tapahtuu n. 3 Mbps - 40 Mbps välillä. 250 simuloidulla kokelaalla vaihteluväli on 2,5 kertaa suurempi. eli n. 7 Mbps - 100 Mbps. Tämän synkronoinnin aiheuttaman verkkoliikenteen määrä on kuormasimulaation alussa vähäisempää ja kasvaa n. tunnissa maksimilukemiinsa. Vastaavasti verkkoliikenteen huippumäärä kasvaa alarajasta kohti ylärajaa testin edetessä.

  Tärkeintä on, että ulos siirtyvän datan määrän pitäisi 4 min (= 4 rivin) sekvenssissä vajota välillä pieneen lukemaan (=kuormatestiohjeessa mainittu "pienin oletettu verkkoliikenteen kuorma"), ja välillä nousta maksimipurskeeseen, joka on vähintään kuormatestiohjeessa mainittu "tasoitettu verkkoliikenteen huippumäärä".

## Mitä kuormitustestissä tapahtuu?

Kuormitustestissä palvelin lähettää kokelaiden koneelle ohjelman, joka toimii kokelaan koneen kaltaisesti esittäen palvelimelle 50 kokelasta. Kokelaat lataavat palvelimelta koetehtävät ja alkavat tehdä satunnaisia tallennuksia palvelimelle kokeeseen. Kokelaat lataavat myös kokeeseen kuuluvia liite- ja mediatiedostoja.

Ulos palvelimelta siirtyneen lukeman suuruus vaihtelee, koska videoiden ja suurten liitetiedostojen lataamista simuloidaan purskeittain 4 minuutin välein. Purskeessa siirtyvän datan määrä on 10 Mt / kokelas (4 minuutin välein). Käytännössä tämä tarkoittaa, että laskutoimituksella kokelaiden määrä × 10 / 60 × 12 saadaan suurin piirtein yhden purskeen Mbps-lukemien summa, joka voi jakautua parin lokirivin sisälle. Tämän vuoksi jakamalla maksimimäärä kahdella, saadaan tasoitettu määrä, joka pitää ylittyä.

Esim. tallennuksien määrä saadaan laskettua esimerkiksi 100 kokelaalle 100 kok × 0,48 tall./kok./s ≈ 48 tall/s ja odotettu latauksien määrä 100 kok × 10 / 60 × 12 ≈ 200 Mbps. Kun tiedonsiirron piikkiin lisätään varapalvelimen synkronointikuorma 3-40 Mbps, saadaan tiedonsiirron huippumäärä 203-240 Mbps. Huippumäärä voi jakautua kahdelle minuutille, jolloin tasoitettu vähimmäishuippumäärä on 102-120 Mbps.

## Miksi kuormitustestiä pitää jatkaa tunnin ajan?

Tähän on useita syitä:
* Palvelin tallettaa tietokantaansa jokaisen "kokelaan" vastauksen. Lisääntyvä vastausdatamäärä voi hidastaa palvelinta, jos kaikki ei ole kunnossa.
* Näin varmistetaan, etteivät isäntäpalvelimen virransäästöasetukset hyökkäää päälle koetilanteen "stabiloitumisen" jälkeen.
* Joissakin verkkokorteissa on havaittu ongelmia, jotka tulevat esiin vain pidemmän käytön jälkeen.
