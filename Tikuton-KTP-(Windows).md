# Tikuttoman KTP:n asennus ja käynnistys Windowsilla

Koetilan palvelimen voi asentaa mihin tahansa Microsoftin tukemaan 64-bittiseen Windows-versioon, jolle on saatavana [Oracle VirtualBox](https://www.virtualbox.org/wiki/Downloads) ja [HashiCorp Vagrant](https://www.vagrantup.com/downloads.html). Ohjelmistojen asennus voi vaatia IT-ammattilaista, mutta asennuksen jälkeen palvelimen käynnistys ja käyttö ovat helppoja.

Koetilan varapalvelin asennetaan kuten koetilan palvelin. Palvelimen rooli vaihdetaan käynnistyksen yhteydessä käynnistysvalikosta samalla tavalla kuin USB-tikulta käynnistettävässä palvelimessa.

Tässä ohjeessa käytetyt ohjelmistoversiot:
 * Windows 10
 * HashiCorp Vagrant 2.00
 * Virtualbox 5.1.28

## Vagrantin ja VirtualBoxin asentaminen

Lataa ja asenna (vaatii uudelleenkäynnistyksen) 64-bittinen [HashiCorp Vagrant](https://www.vagrantup.com/downloads.html) ja [Oracle VirtualBox](https://www.virtualbox.org/wiki/Downloads). Asentaminen vaatii ylläpitäjän oikeudet.

## KTP:n asentaminen ja käynnistäminen

Virtuaalikoneet on asennettava samalla tunnuksella, jolla niitä käytetäänkin. Tunnuksella ei tarvitse olla ylläpitäjän oikeuksia. Seuraavat työvaiheet tehdään tällä tunnuksella.

1. Tee käyttäjän kotihakemiston alle hakemistot `ktp-jako` ja `ktp`. Kotihakemiston sijainnin näet kirjoittamalla Exploreriin `%HOMEDRIVE%%HOMEPATH%` tai komentoriville `echo %HOMEDRIVE%%HOMEPATH%`. Koko virtuaalikone luodaan kotihakemistoon. Käytännössä asennus ei onnistu, jos kotihakemisto on verkkolevyllä.
1. Lataa tiedosto [Vagrantfile](http://static.abitti.fi/usbimg/qa/vagrant/Vagrantfile) hakemistoon `ktp`. Varmista latauksen jälkeen, että tallentamasi tiedoston nimi on todella `Vagrantfile` eikä esim. `Vagrantfile.txt`.
1. Avaa komentokehote (command prompt, cmd), siirry `ktp`-hakemistoon ja käynnistä virtuaalikone:
```
%HOMEDRIVE%
cd %HOMEPATH%\ktp
vagrant up
```
4. Silloin tällöin käynnistys päättyy virheilmoitukseen `error: --macaddress: RTGetOpt: Command line option needs argument`. Käynnistä silloin virtuaalikone uudelleen.

Jokaisella käynnistyskerralla Vagrant tarkistaa ja lataa virtuaalikoneen päivittyneen levynkuvan palvelimelta. Jos haluat estää version päivittymistä, käynnistä virtuaalikone ilman internet-yhteyttä.

Jos koneessa on useampi verkkokortti (HUOM: linkin pitää olla ylhäällä eli esim. verkkojohdon kytkimessä kiinni), kysytään em. komentoa suorittaessa mikä niistä annetaan KTP:lle. Valitse tähän se verkkokortti, joka on liitetty tutkintoverkkoon (yleensä ethernet eikä WLAN).

Kun virtuaalikoneimage on latautunut, varmista että Windows ei ole antanut verkkokortille kiinteää IP-osoitetta. Muuta siis verkkokortti hakemaan verkko-osoitteet DHCP-protokollalla.

Huom: `vagrant up` tulee lopulta päättymään virheeseen `Timed out while waiting for the machine to boot`, mutta virtuaalikone nousee pystyyn virheilmoituksesta huolimatta.

## Pikakuvake KTP:n käynnistämiseen

Näin voit tehdä virtuaalikoneen käynnistävän pikakuvakkeen työpöydälle:
1. Klikkaa työpöytää oikealla ja valitse `New` > `Shortcut`
1. Etsi `vagrant.exe`, se sijaitsee oletuksena `C:\HashiCorp\Vagrant\bin\vagrant.exe` ja klikkaa `Next`
1. Anna pikakuvakkeelle nimi, esim. "Käynnistä KTP", ja klikkaa `Finish`
1. Klikkaa juuri luomaasi pikakuvaketta > `Properties`
1. Täydennä välilehdelle `Shortcut` seuraavat kentät:
 * `Target`: lisää tähän perään välilyönti ja `up` eli esim. `C:\HashiCorp\Vagrant\bin\vagrant.exe up`
 * `Start`: kirjoita tähän `%HOMEDRIVE%%HOMEPATH%\ktp`
6. Klikkaa `OK`

## Koetehtävien ja koesuoritusten siirto KTP:n ja isäntäkoneen välillä

Hakemiston `ktp-jako` sisältö näkyy virtuaalikoneessa `/media/usb1`-hakemistossa (johon on linkki työpöydällä). Voit kertoa kokeiden järjestäjille, että `ktp-jako` on eräänlainen virtuaalinen USB-tikku. Katso lisää [kokeen järjestäjän ohjeesta](Tikuton-KTP-(käyttö)).

## Tikuttoman KTP:n päivittäminen

YTL julkaisee pääsääntöisesti uuden virtuaalikoneen aina uuden tikkuversion yhteydessä. Virtuaalikone päivitetään näin:

1. Avaa komentokehote (command prompt, cmd), siirry ktp-hakemistoon ja päivitä virtuaalikone:
```
%HOMEDRIVE%
cd %HOMEPATH%\ktp
vagrant destroy -f
```
2. Lataa selaimella uusi Vagrantfile hakemistoon ktp siten, että se korvaa aiemman tiedoston.
3. Jatka edellisessä komentokehotteessa päivittämällä virtuaalikone:
```
vagrant box update
vagrant box prune
vagrant up
```
Tämä päivittää ja käynnistää virtuaalikoneen.