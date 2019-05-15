# usb-monster KTP:lla

Abitin version 113 KTP:lla on testimielessä USB-tikkujen massakopiointiin käytettävä [usb-monster](https://github.com/digabi/usb-monster), jonka YTL on tehnyt yo-tikkujen kirjoittamiseen. usb-monsterin voi asentaa omalle Linux-koneelle, mutta sitä voi kokeilla käynnistämällä kopiointikoneelle KTP:n.

 1. Lataa Etcher-levynkuva ([koe-etcher.zip](http://static.abitti.fi/etcher-usb/koe-etcher.zip) tai [ktp-etcher.zip](http://static.abitti.fi/etcher-usb/ktp-etcher.zip)).
 1. Pura lataamasi zip-tiedosto. Levynkuvat ovat tiedostoissa `Koe.img` ja `KTP.img`.
 1. Formatoi USB-muistitikku exFAT-formaatilla. Tämä onnistuu sekä Windows 10:lla että macOS:lla. Tämä on välttämätöntä, koska kokelaan tikun levykuva on yli 4 Gt eikä mahdu normaalille FAT-formatoidulle muistitikulle.
 1. Kopioi haluamasi levynkuvatiedosto(t) tälle exFAT-formatoidulle USB-muistille.
 1. Avaa pääteikkuna: `verkko / nätet` > Ctrl-Shift-T
 1. Hankkiudu rootiksi: `sudo su -`
 1. Liitä levynkuvat sisältävä USB-muisti tietokoneeseen.
 1. Käynnistä kirjoitusohjelma: `sh /usr/local/lib/digabi-dd-curses/digabi-dd-curses /media/usb1/Koe.img`, jossa jälkimmäinen polku osoittaa USB-muistille tallettamaasi tiedostoon. Huomaa isot ja pienet kirjaimet (`Koe.img` ja `KTP.img`)
 1. Liitä nyt kirjoitettavat USB-muistit tietokoneeseen ja paina jotain muuta näppäintä kuin `X` tai `Enter`.
 1. Odota tikkujen kirjoittamista ja tarkistamista.
 1. Kirjoittamisen jälkeen paina jotain näppäintä. Jos haluat toistaa kirjoituksen, paina nuoli ylös ja `Enter`.

# Sekalaisia havaintoja

 * Jos ohjelma kaatuu virheeseen etkä näe omia komentojasi, anna komento `stty sane`

# Tehokkaan kopiointikoneen rakentaminen

Varsinaisessa kopiointikoneessa tehokkuus syntyy:
 * USB-porttien määrästä. Mitä enemmän tikkuja voit kirjoittaa kerralla, sitä parempi. YTL:llä yhteen koneeseen on liitetty 6 kpl 10-porttista USB3-hubia.
 * USB-kontrollerien määrästä. Jos kontrollerilla on hoidettavanaan paljon USB-hubeja, kontrolleri ei pysty puskemaan dataa maksiminopeutta ja kirjoitusnopeus kärsii. YTL:llä yhteen kontrolleriin on liitetty yksi USB3-hubi.
 * Prosessorin tehosta. Prosessorin tehoa tarvitaan tikkujen varmistamisessa. Ihmeitä ei vaadita. YTL:n koneissa on i5-tason prosessori.
 * Muistin määrästä. Muistia tulisi olla sen verran, että kirjoitettava image mahtuu kerralla muistiin. 8 gigaa riittää.

Tikkujen kopiointi tällä tavoin on hubeille poikkeuksellista käyttöä. Portit joutuvat fyysisesti koville ja dataa kulkee vikkelästi. Varaudu yllätyksiin ja siihen, että USB-hubisi myyjä/valmistaja irtisanoutuu kaikista kohtaamistasi ongelmista.