# Tikuttoman KTP:n käyttö

Tässä lyhyessä ohjeessa on tiivistetyt ohjeet koetilan palvelimen (KTP) käyttöön, kun Oracle VirtualBox ja HashiCorp Vagrant on asennettu. Näitä ohjeita voi käyttää pohjana lopullisia paikallisia ohjeita laadittaessa. Lopullisia kaikissa palvelimissa toimivia ohjeita on vaikea antaa, koska asennukset poikkeavat aina jonkin verran toisistaan.

 1. Jos et halua KTP:n päivittävän itseään, irrota palvelin internetistä. Ylioppilaskokeessa internet-yhteyden on oltava aina katkaistuna.
 1. Kopioi koetehtävät (`.meb` tai `.zip`) `ktp-jako`-hakemistoon. Tämän hakemiston sisältö näkyy KTP:lle kuten USB-siirtotikku.
 1. Käynnistä KTP käyttöjärjestelmäkohtaisen ohjeen mukaisesti: mene `ktp`-hakemistoon ja anna komento `vagrant up`. *Saattaa olla, että koneen asentaja on korvannut tämän pikakuvakkeella.*
 1. Käynnistyksen yhteydessä saatetaan kysyä mihin verkkoadapteriin KTP liitetään. *Noudata tässä koneen asentajan ohjeita (yleensä ethernet, mutta nimi vaihtelee konekohtaisesti).*
 1. Siirry KTP:n ikkunaan ja lataa koetehtävät normaalisti Tuo uudet koetehtävät -painikkeesta. Näet `ktp-jako`-hakemiston sisällön valitsemalla työpöydältä löytyvän linkin.
 1. Pidä koe normaalisti.
 1. Talleta koesuoritukset KTP:lla samaan hakemistoon, josta hait koetehtävät. Koesuoritukset sisältävä tiedosto näkyy nyt `ktp-jako`-hakemistossa. Voit siirtää ne sieltä Abitin verkkopalveluun tai ylioppilaskokeen tutkintopalveluun.
 1. Sammuta KTP oikeasta ylänurkasta.
