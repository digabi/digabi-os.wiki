## Tikuton koetilan palvelin (KTP)

Nämä tekniset ohjeet kertovat kuinka Linux- tai Windows-palvelimelle asennetaan tikuttoman koetilan palvelimen (KTP) vaatimat ohjelmistot (Oracle VirtualBox ja HashiCorp Vagrant). Linux-esimerkkinä käytetään Ubuntua, mutta jakeluna voi käyttää mitä tahansa VirtualBoxin ja Vagrantin tukemaa Linuxia. Sekä Abitti- että ylioppilaskokeessa sekä koetilan palvelimen että varapalvelimen on oltava keskenään samanlaisia: joko virtualisoituja tai USB-tikuilta käynnistettyjä.

Ylioppilaskokeessa käytettävien palvelimien tehovaatimukset ja ohjelmistoversiot kuvataan lautakunnan yleisissä [määräyksissä ja ohjeissa](https://www.ylioppilastutkinto.fi/maaraykset).

Ohjelmistojen asennus tapahtuu samalla tavalla Abitti- ja ylioppilaskokeeseen. Ohjelmistoja ei tarvitse asentaa uudelleen ylioppilaskokeeseen. Rehtori lataa ylioppilaskokeessa käytetyn palvelimen `Vagrantfile`-tiedoston tutkintopalvelussa ja toimittaa sen palvelimien ylläpitäjälle. Tämän tiedoston avulla palvelimen ylläpitäjä voi korvata Abittissa käytettävän virtuaalipalvelimen ylioppilaskokeessa käytettävällä virtuaalipalvelimella.

 * [Tikuttoman KTP:n asennus ja käynnistys Ubuntulla](Tikuton-KTP-(Ubuntu))
 * [Tikuttoman KTP:n asennus ja käynnistys Windowsilla](Tikuton-KTP-(Windows))
 * [Loppukäyttäjän eli kokeen järjestäjän ohje](Tikuton-KTP-(käyttö))
 * [Tikuttoman KTP:n päivitys Ubuntulla/Windowsilla](Tikuton-KTP-(päivitys))
 * [Abitti-KTP:n korvaaminen yo-KTP:lla (ja päinvastoin)](Abitti-YO-Abitti)
 * [FAQ ongelmatilanteiden varalta](Tikuton-KTP-(FAQ))
 * [Muutoshistoria](Muutosloki). Huomaa, että näiden yksittäisiä muutoksia voi tarkastella otsikon alta (esim. tällä sivulla `Home` > `X revisions`).