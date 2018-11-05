# usb-monster KTP:lla

Abitin version 112 KTP:lla on testimielessä USB-tikkujen massakopiointiin käytettävä [usb-monster](https://github.com/digabi/usb-monster), jonka YTL on tehnyt yo-tikkujen kirjoittamiseen. usb-monsterin voi asentaa omalle Linux-koneelle, mutta sitä voi kokeilla käynnistämällä kopiointikoneelle KTP:n.

 1. Kopioi haluamasi levynkuva(t) normaalille FAT-formatoidulle USB-muistille
 1. Avaa pääteikkuna: verkko / nätet > Ctrl-Shift-T
 1. Hankkiudu rootiksi: `sudo su -`
 1. Liitä KTP:lle levynkuvat sisältämä USB-muisti
 1. Kytke automount pois päältä: `mv /etc/udev/rules.d/80-auto-mount-usb.rules /etc/udev/rules.d/80-auto-mount-usb.rules.disabled`
 1. Kytke USB-tikun irtoamista valvova prosessi pois päältä: `systemctl stop digabi-monitor-usb-errors`
 1. Käynnistä usb-monster, esim.: `python2 /usr/local/lib/digabi-dd-curses/write_dd.py /media/usb1/koe.dd`
    * Opeta usb-monsterille ensin USB-hubiesi numerointi. Tämä pitää toistaa jokaisen bootin jälkeen, koska USB-väylän osoitteet muuttuvat bootissa. Voit myös ohittaa tämän vaiheen.
    * Liitä tikkuja koneeseen ja poista valmiit.
    * Poistu painamalla X.
 1. Kytke automount päälle: `mv /etc/udev/rules.d/80-auto-mount-usb.rules.disabled /etc/udev/rules.d/80-auto-mount-usb.rules`

# Sekalaisia havaintoja

 * Jos et kytke automounttia päälle kirjoituksen jälkeen, ei kyseinen KTP tunnista tikkuja automaattisesti seuraavallakaan käyttökerralla. Siinä tapauksessa kytke automount päälle em. ohjeen mukaisesti.
 * Jos ohjelma kaatuu virheeseen etkä näe omia komentojasi, anna komento `stty sane`

# Tehokkaan kopiointikoneen rakentaminen

Varsinaisessa kopiointikoneessa tehokkuus syntyy:
 * USB-porttien määrästä. Mitä enemmän tikkuja voit kirjoittaa kerralla, sitä parempi. YTL:llä yhteen koneeseen on liitetty 6 kpl 10-porttista USB3-hubia.
 * USB-kontrollerien määrästä. Jos kontrollerilla on hoidettavanaan paljon USB-hubeja, kontrolleri ei pysty puskemaan dataa maksiminopeutta ja kirjoitusnopeus kärsii. YTL:llä yhteen kontrolleriin on liitetty yksi USB3-hubi.
 * Prosessorin tehosta. Prosessorin tehoa tarvitaan tikkujen varmistamisessa. Ihmeitä ei vaadita. YTL:n koneissa on i5-tason prosessori.
 * Muistin määrästä. Muistia tulisi olla sen verran, että kirjoitettava image mahtuu kerralla muistiin. 8 gigaa riittää.

Tikkujen kopiointi tällä tavoin on hubeille poikkeuksellista käyttöä. Portit joutuvat fyysisesti koville ja dataa kulkee vikkelästi. Varaudu yllätyksiin ja siihen, että USB-hubisi myyjä/valmistaja irtisanoutuu kaikista kohtaamistasi ongelmista.