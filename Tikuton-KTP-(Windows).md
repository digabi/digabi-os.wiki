# Windows (testattu: vagrant 2.0.0 & virtualbox 5.1.28)

_Huom! Tässä neuvottu tikuttoman KTP:n asennus on testivaiheessa. Ohjeet on tarkoitettu tietotekniikan ammattilaisille. Lautakunta päättää vuoden 2018 alussa voiko tikutonta KTP:ta käyttää USB-tikkuihin perustuvan ratkaisun rinnalla jo kevään 2018 ylioppilaskokeissa._

1. Lataa ja asenna (vaatii uudelleenkäynnistyksen) 64-bittinen Vagrant https://www.vagrantup.com/downloads.html ja Virtualbox https://www.virtualbox.org/wiki/Downloads
1. Tee käyttäjän kotihakemiston alle hakemistot ktp-jako ja ktp
1. Lataa tiedosto http://static.abitti.fi/usbimg/qa/vagrant/Vagrantfile ktp-hakemistoon. Näet kotihakemiston polun, kun annat komennon `echo %HOMEDRIVE%%HOMEPATH%`
1. Avaa komentokehote (command prompt) ktp-hakemistossa ja lataa + käynnistä virtuaalikone komennolla:
```
vagrant up
```
5. (jos tulee virhe "error: --macaddress: RTGetOpt: Command line option needs argument", aja `vagrant up` uudestaan)

Jos koneessa on useampi verkkokortti (HUOM: linkin pitää olla ylhäällä eli esim. kytkimessä kiinni), kysytään em. komentoa suorittaessa mikä niistä annetaan ktp:lle. Kun virtuaalikoneimage on latautunut, varmista että Windows ei enää itse ole verkossa (miten?). Huom: Tällä versiolla `vagrant up` tulee lopulta päättymään virheeseen `Timed out while waiting for the machine to boot`, mutta virtuaalikoneen olisi pitänyt nousta pystyyn siitä huolimatta.

Hakemiston ktp-jako sisältö näkyy virtuaalikoneessa /media/usb1-hakemistossa (johon on linkki työpöydällä).
