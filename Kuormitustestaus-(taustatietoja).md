# Kuormitustestaus - taustatietoja

Tämä tekninen dokumentti kertoo taustatietoja [koetilan palvelimen kuormitustetauksesta](https://www.ylioppilastutkinto.fi/ylioppilastutkinto/digitaalinen-ylioppilastutkinto/koetilan-palvelimen-kuormitustestaus).

## Mitä kuormitustestissä tapahtuu?

Kuormitustestin ensimmäisessä vaiheessa koetilan palvelin synkronoituu varapalvelimelle. Tässä vaiheessa nähdään miten nopea palvelinten välinen verkko ja levyt ovat.

Kun palvelimelle ladataan kuormitustestin sisältävä koe, palvelin käynnistää kokelaiden koneilla testiohjelman. Se toimii kokelaan koneen kaltaisesti esittäen palvelimelle 50 kokelasta. Kokelaat lataavat palvelimelta koetehtävät ja alkavat tehdä satunnaisia tallennuksia palvelimelle kokeeseen. Kokelaat lataavat myös kokeeseen kuuluvia liite- ja mediatiedostoja ensimmäisen minuutin aikana ja sen jälkeen neljän minuutin välein.

## Miten voin lähettää kuormitustestauksen lokitiedot Abitti-tuelle?

Jos haluat konsultoida Abitti-tukea virtualisoidun palvelimien kuormitustestauksen tuloksista (esim. testin vaatimukset eivät täyty), voit lähettää lokitiedot Naksun avulla Abitti-tuelle. Ohjeet löydät kuormitustestausohjeesta ([suomeksi](https://www.ylioppilastutkinto.fi/ylioppilastutkinto/digitaalinen-ylioppilastutkinto/koetilan-palvelimen-kuormitustestaus), [på svenska](https://www.ylioppilastutkinto.fi/sv/studentexamen/den-digitala-studentexamen/belastningstestning-for-provlokalens-server)).

Täydellisten kuormitustestitietojen lähettäminen edellyttää, että olet käyttänyt uusinta kuormitustestikoetta. Kokeen löydät em. ohjesivulta.

Lokien lähettäminen edellyttää, että koetilan palvelimen isäntäkoneella on internet-yhteys.

## Miten voi lähettää kuormitustestauksen lokitiedot, jos isäntäkoneella ei ole internet-yhteyttä?

Naksu pakkaa saatavilla olevat lokitiedot päivämäärällä ja kellonajalla nimettyyn zip-tiedostoon, joka talletetaan ktp-jako -hakemistoon (esim. `ktp-jako/2020-07-27_18-56-01.zip`). Jos automaattinen lähetys ei onnistu, tee näin:

 * Siirrä em. tiedosto johonkin käytössäsi olevaan tiedostonjakopalveluun (esim. Google Drive, Owncloud, Dropbox)
 * Lähetä Abitti-tuelle tiedoston jakolinkki
 * Poista tiedosto, kun Abitti-tuki on vastaanottanut sen

## Lisätietoja verkko/nätet -ikkunan sarakkeista

* `I/O: X %`: Levyoperaatioiden odotteluun kuluva osuus. Ks. `top` ja yläosasta `wa` (IO-wait).

* `Tall.: X kpl ( Y / s)`: Kuormitustestikokeen jokainen simuloitu kokelas lähettää palvelimelle vastauspäivityksen kahden sekunnin välein. Koska tallentaminenkin kestää jonkin aikaa, 100 kokelasta tuottaa käytännössä n. 48 tallennusta sekunnissa, eli n. 2880 tallennusta minuutissa. Raportoidut määrät voivat vaihdella 1-2% ilman että niihin tarvitsee reagoida.

* `x̄ A ms ( B - C)`: Vaihteluvälin maksimiarvon (C) kasvu kertoo siitä, että palvelin ei pysty palvelemaan kaikkia kokelaita. Jos käytät kuormatestausta Abitti-verkon testaamiseen, huomioi, että langattomien verkkojen luonteesta johtuen vasteaikojen vaihteluväli voi niissä olla suurempi kuin langallisissa verkoissa.

* `CPU X%`: Tämä on nimenomaan virtuaalikoneen havaitseman prosessorin kuorma. Jos kuorma on jatkuvasti korkea (yli 70%), tutki isäntäkoneen prosessorikuormaa. Mikäli tämä ei nouse vastaavasti, kytke prosessorin virransäästöasetukset pois päältä.

* `Ulk. lait. X`: Virtuaalinen palvelin näyttäytyy verkon ulkopuolisena laitteena, joten jos verkossa käytetään virtuaalipalvelinta ja varapalvelinta, voi ulkopuolisten laitteiden määrä näkyä lkm 2. Lisäksi jotkut kytkinlaitteet saattavat näkyä ulkopuolisina laitteina. Tämän määrän saat helpoimmin selville kun ajat kuormitustestausta verkossa, jossa tiedät, että ulkopuolisia laitteita ei ole.

* `X/Y Mbps`: Ks. "Palvelimen verkkoliikenteen nopeus" alla.

## Palvelimen verkkoliikenteen nopeus

Jos kuormitustestausta on tehty tarpeeksi suurella kokelasmäärällä (150 tai enemmän), niin käytännössä jälkimmäisen ulosmenevän datan määrän maksimilukemasta voi päätellä myös verkon tai palvelimen tiedonsiirron kapasiteettia: esim. 100Mbps verkossa ei lukema koskaan nouse yli n. 110Mbps:n, kun taas 1Gbps verkossa pitäisi esiintyä selkeästi suurempia lukuja.

Varapalvelimen alkusynkronoinnin aikana ulosmenevän datan määrän pitäisi nousta selvästi yli 110Mbps:n.

Olennaisinta tulkinnan kannalta on, että ulosmenevän datan määrä on purskeinen. Videoiden lataus käynnistetään 4 minuutin välein, ja hyvin toimivassa koeverkossa niiden pitäisi latautua reilussa minuutissa, eli luvun pitää välillä päätyä selvästi alempaan lukemaan.

Ulosmenevän datan määrä sisältää myös varapalvelimen jatkuvan synkronoinnin aiheuttaman verkkoliikenteen: siksi luku ei kuormatestin aikana koskaan laske 0:aan asti videolatauspurskeiden välissäkään. Varapalvelimen jatkuvan synkronoinnin aiheuttaman verkkoliikenteen määrä on myös vaihtelevaa ja riippuu simuloitujen kokelaiden määrästä. 100 simuloidulla kokelaalla vaihtelua tapahtuu n. 3 Mbps - 40 Mbps välillä. 250 simuloidulla kokelaalla vaihteluväli on 2,5 kertaa suurempi. eli n. 7 Mbps - 100 Mbps. Tämän synkronoinnin aiheuttaman verkkoliikenteen määrä on kuormasimulaation alussa vähäisempää ja kasvaa n. tunnissa maksimilukemiinsa. Vastaavasti verkkoliikenteen huippumäärä kasvaa alarajasta kohti ylärajaa testin edetessä.

Tärkeintä on, että ulos siirtyvän datan määrän pitäisi 4 min (= 4 rivin) sekvenssissä vajota välillä pieneen lukemaan (alla olevassa taulukossa "pienin oletettu verkkoliikenteen kuorma"), ja välillä nousta maksimipurskeeseen, joka on vähintään kuormatestiohjeessa mainittu "tasoitettu verkkoliikenteen huippumäärä". "Pienin oletettu verkkoliikenteen kuorma" koostuu koetilan palvelimen ja varapalvelimen välisestä synkronointiliikenteestä.

Ulos palvelimelta siirtyneen lukeman suuruus vaihtelee, koska videoiden ja suurten liitetiedostojen lataamista simuloidaan purskeittain 4 minuutin välein. Purskeessa siirtyvän datan määrä on 10 Mt / kokelas (4 minuutin välein). Käytännössä tämä tarkoittaa, että laskutoimituksella kokelaiden määrä × 10 / 60 × 12 saadaan suurin piirtein yhden purskeen Mbps-lukemien summa, joka voi jakautua parin lokirivin sisälle. Tämän vuoksi jakamalla maksimimäärä kahdella, saadaan tasoitettu määrä, joka pitää ylittyä.

Esim. tallennuksien määrä saadaan laskettua esimerkiksi 100 kokelaalle 100 kok × 0,48 tall./kok./s ≈ 48 tall/s ja odotettu latauksien määrä 100 kok × 10 / 60 × 12 ≈ 200 Mbps. Tämä on alla olevan taulukon "laskennallinen ulosmenevän verkkoliikenteen kuorma". Kun tiedonsiirron piikkiin lisätään varapalvelimen synkronointikuorma 3-40 Mbps, saadaan tiedonsiirron huippumäärä 203-240 Mbps. Huippumäärä voi jakautua kahdelle minuutille, jolloin tasoitettu vähimmäishuippumäärä on 102-120 Mbps. Tämä on kuormatestiohjeen "tasoitettu verkkoliikenteen huippumäärä".

| Tietokoneiden määrä (kpl) | Simuloitujen kokelaiden määrä (kpl) | Pienin oletettu verkkoliikenteen kuorma (Mbps) | Laskennallinen ulosmenevän verkkoliikenteen kuorma (Mbps) |
|-----|-----|-----|-----|
| 1 |  50 | 1-20 | 101-120 |
| 2 | 100 | 3-40 | 203-240 |
| 3 | 150 | 4-60 | 304-360 |
| 4 | 200 | 6-80 | 406-480 |
| 5 | 250 | 7-100 | 507-600 |

## Miksi kuormitustestiä pitää jatkaa tunnin ajan?

Tähän on useita syitä:
* Palvelin tallettaa tietokantaansa jokaisen "kokelaan" vastauksen. Lisääntyvä vastausdatamäärä voi hidastaa palvelinta, jos kaikki ei ole kunnossa.
* Näin varmistetaan, etteivät isäntäpalvelimen virransäästöasetukset hyökkäää päälle koetilanteen "stabiloitumisen" jälkeen.
* Joissakin verkkokorteissa on havaittu ongelmia, jotka tulevat esiin vain pidemmän käytön jälkeen.

## Lisää analyysityökaluja

Jos haluat seurata tarkemmin varapalvelimen synkronoinnin aiheuttamaa verkkoliikennettä, voit käynnistää kuormasimulaation monitorin myös siellä. HUOM: Nämä lukemat eivät suoraan korreloi palvelimen lokirivien kanssa, koska minuutin aikahaarukat eivät osu samaan kohtaan.

 1. Avaa `sync`-välilehti
 1. Avaa siihen uusi terminaali-ikkuna painamalla `Ctrl-Shift-T`
 1. Käynnistä komento `performance-monitor`

## Palvelinten välisen verkkoliikenteen nopeuden selvittäminen iperf3:lla

`iperf3` on sovellus, jolla on helppo mitata palvelimen ja varapalvelimen välisen verkkoliikenteen nopeus. Testiä voi käyttää parhaiden verkkoasetusten etsimiseen, jos kuormitustesti viittaa ongelmiin nimenomaan verkkoliikenteen nopeudessa.

Tee näin:

 1. Avaa koetilan palvelimella `verkko/nätet`-välilehti
 1. Avaa koetilan varapalvelimella `sync`-väliehti
 1. Avaa molempiin uusi terminaali-ikkuna painamalla `Ctrl-Shift-T`
 1. Anna koetilan palvelimella komento `iperf3 -s`
 1. Anna koetilan varapalvelimella komento `iperf3 -c 10.10.0.11`, jolloin varapalvelin alkaa lähettää dataa palvelimelle. Kiinnostava sarake on `Bitrate`. 1 gigabitin verkolla siedettävät nopeudet ovat noin 700 Mbit sekunnissa.
 1. Anna sen jälkeen koetilan varapalvelimella komento `iperf3 -c 10.10.0.11 -R`, jolloin palvelin alkaa lähettää dataa varapalvelimelle. 

Vaikka normaalikokeessa dataa siirretään nimenomaan palvelimelta varapalvelimelle, kannattaa nopeudet testata molempiin suuntiin. Voihan olla, että varapalvelinta tarvitaan ihan oikeasti.

Tässä esimerkkitulostus palvelimien välillä olevalla suoralla kaapelilla 1 gigabitin verkkokorteilla:

```
digabi@ktp2:~$ iperf3 -c 10.10.0.11
Connecting to host 10.10.0.11, port 5201
[  5] local 10.10.0.12 port 34994 connected to 10.10.0.11 port 5201
[ ID] Interval           Transfer     Bitrate         Retr  Cwnd
[  5]   0.00-1.00   sec  87.5 MBytes   733 Mbits/sec    0   67.0 KBytes       
[  5]   1.00-2.00   sec  90.6 MBytes   761 Mbits/sec    0   67.0 KBytes       
[  5]   2.00-3.00   sec  91.9 MBytes   770 Mbits/sec    0   67.0 KBytes       
[  5]   3.00-4.00   sec  90.8 MBytes   762 Mbits/sec    0   67.0 KBytes       
[  5]   4.00-5.00   sec  89.9 MBytes   754 Mbits/sec    0   67.0 KBytes       
[  5]   5.00-6.00   sec  88.7 MBytes   744 Mbits/sec    0   67.0 KBytes       
[  5]   6.00-7.00   sec  87.3 MBytes   732 Mbits/sec    0   67.0 KBytes       
[  5]   7.00-8.00   sec  89.0 MBytes   747 Mbits/sec    0   67.0 KBytes       
[  5]   8.00-9.00   sec  88.7 MBytes   744 Mbits/sec    0   67.0 KBytes       
[  5]   9.00-10.00  sec  89.3 MBytes   749 Mbits/sec    0   67.0 KBytes       
- - - - - - - - - - - - - - - - - - - - - - - - -
[ ID] Interval           Transfer     Bitrate         Retr
[  5]   0.00-10.00  sec   894 MBytes   750 Mbits/sec    0             sender
[  5]   0.00-10.04  sec   893 MBytes   746 Mbits/sec                  receiver

iperf Done.
```