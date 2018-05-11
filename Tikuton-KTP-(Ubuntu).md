# Tikuttoman KTP:n asennus ja käynnistys Ubuntulla

Tässä ohjeessa neuvotaan tikuttoman koetilan palvelimen (KTP) asennus Ubuntulla, mutta asennuksen voi tehdä mihin tahansa 64-bittiseen Linux-käyttöjärjestelmään, jolle on saatavana [Oracle VirtualBox](https://www.virtualbox.org/wiki/Linux_Downloads) ja [HashiCorp Vagrant](https://www.vagrantup.com/downloads.html). Ohjelmistojen asennus voi vaatia IT-ammattilaista, mutta asennuksen jälkeen palvelimen käynnistys ja käyttö ovat helppoja.

Koetilan varapalvelin asennetaan kuten koetilan palvelin. Palvelimen rooli vaihdetaan käynnistyksen yhteydessä käynnistysvalikosta samalla tavalla kuin USB-tikulta käynnistettävässä palvelimessa.

Tässä ohjeessa käytetyt ohjelmistoversiot:
 * Ubuntu 17.04 server (64-bittinen)
 * HashiCorp Vagrant 1.9.1
 * Virtualbox 5.1.22

## Minimaalisen Ubuntu-palvelimen asennus

1. Varmista, että asennusmedia on 64-bittinen.
1. Aloita palvelimen asennus Ubuntun ohjeiden mukaan. Asenna vain oletuksena asennettava "standard system utilities"
1. Kirjaudu sisään ylläpitäjänä ja anna pääteikkunaan seuraava komento:
```
sudo apt-get install --no-install-recommends virtualbox-qt vagrant ubuntu-desktop terminator
```

## KTP:n asentaminen ja käynnistäminen

Virtuaalikoneet on asennettava samalla tunnuksella, jolla niitä käytetäänkin. Tunnuksella ei tarvitse olla ylläpitäjän oikeuksia. Seuraavat työvaiheet tehdään tällä tunnuksella.

1. Tee kotihakemiston alle hakemistot `ktp-jako` ja `ktp` ajamalla terminaali-ikkunassa: 
```
mkdir ~/ktp-jako ~/ktp
```
2. Lataa tiedosto [Vagrantfile](http://static.abitti.fi/usbimg/qa/vagrant/Vagrantfile) hakemistoon `~/ktp` ajamalla terminaali-ikkunassa: 
```
cd ~/ktp
wget http://static.abitti.fi/usbimg/qa/vagrant/Vagrantfile
```
3. Lataa + käynnistä virtuaalikone ajamalla edelleen samassa hakemistossa komento:
```
vagrant up
```
Jokaisella käynnistyskerralla Vagrant tarkistaa ja lataa virtuaalikoneen päivittyneen levynkuvan palvelimelta. Jos haluat estää version päivittymistä, käynnistä virtuaalikone ilman internet-yhteyttä.

Jos koneessa on useampi verkkokortti (HUOM: linkin pitää olla ylhäällä eli esim. verkkojohdon kytkimessä kiinni), kysytään em. komentoa suorittaessa mikä niistä annetaan KTP:lle. Valitse tähän se verkkokortti, joka on liitetty tutkintoverkkoon (yleensä ethernet eikä WLAN).

Kun virtuaalikoneimage on latautunut, varmista että Ubuntu ei ole antanut verkkokortille kiinteää IP-osoitetta. Muuta siis verkkokortti hakemaan verkko-osoitteet DHCP-protokollalla.

Huom: `vagrant up` tulee lopulta päättymään virheeseen `Timed out while waiting for the machine to boot`, mutta virtuaalikone nousee pystyyn virheilmoituksesta huolimatta.

## Koetehtävien ja koesuoritusten siirto KTP:n ja isäntäkoneen välillä

Hakemiston `ktp-jako` sisältö näkyy virtuaalikoneessa `/media/usb1`-hakemistossa (johon on linkki työpöydällä). Voit kertoa kokeiden järjestäjille, että `ktp-jako` on eräänlainen virtuaalinen USB-tikku. Katso lisää [kokeen järjestäjän ohjeesta](Tikuton-KTP-(käyttö)).

## Tikuttoman KTP:n päivittäminen

YTL julkaisee pääsääntöisesti uuden virtuaalikoneen aina uuden tikkuversion yhteydessä. Virtuaalikone päivitetään näin:

1. Poista vanha virtuaalikone ajamalla terminaali-ikkunassa:
```
cd ~/ktp
vagrant destroy -f
```
2. Lataa tiedosto Vagrantfile hakemistoon ~/ktp ajamalla terminaali-ikkunassa:
```
rm Vagrantfile
wget http://static.abitti.fi/usbimg/qa/vagrant/Vagrantfile
```
3. Lataa + käynnistä virtuaalikone ajamalla edelleen samassa hakemistossa komento:
```
vagrant up
```
