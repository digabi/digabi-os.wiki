# Ubuntu 17.04 server (testattu: vagrant 1.9.1 & virtualbox 5.1.22)

_Huom! Tässä neuvottu tikuttoman KTP:n asennus on testivaiheessa. Ohjeet on tarkoitettu tietotekniikan ammattilaisille. Lautakunta päättää vuoden 2018 alussa voiko tikutonta KTP:ta käyttää USB-tikkuihin perustuvan ratkaisun rinnalla jo kevään 2018 ylioppilaskokeissa._

## minimaalisen serverin asennus

1. asennettiin vain oletuksena asennettava "standard system utilities"
1. `sudo apt-get install --no-install-recommends virtualbox-qt vagrant ubuntu-desktop terminator`

## ktp:n käynnistäminen

1. Tee kotihakemiston alle hakemistot ktp-jako ja ktp ajamalla terminaali-ikkunassa: 
```
mkdir ~/ktp-jako ~/ktp
```
2. Lataa tiedosto http://static.abitti.fi/usbimg/qa/vagrant/Vagrantfile hakemistoon ktp ajamalla terminaali-ikkunassa: 
```
cd ~/ktp
wget http://static.abitti.fi/usbimg/qa/vagrant/Vagrantfile
```
3. Lataa + käynnistä virtuaalikone ajamalla edelleen samassa hakemistossa komento:
```
vagrant up
```

Jos koneessa on useampi verkkokortti (HUOM: linkin pitää olla ylhäällä eli esim. kytkimessä kiinni), kysytään em. komentoa suorittaessa mikä niistä annetaan ktp:lle. Kun virtuaalikoneimage on latautunut, varmista että Ubuntu ei ole antanut verkkokortille kiinteää IP-osoitetta. Muuta siis verkkokortti hakemaan verkko-osoitteet DHCP-protokollalla.

Huom: Tällä versiolla `vagrant up` tulee lopulta päättymään virheeseen `Timed out while waiting for the machine to boot`, mutta virtuaalikoneen olisi pitänyt nousta pystyyn siitä huolimatta.

Hakemiston ktp-jako sisältö näkyy virtuaalikoneessa /media/usb1-hakemistossa (johon on linkki työpöydällä).
