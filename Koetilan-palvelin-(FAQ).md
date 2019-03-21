# FAQ

## Miten näen mikä on koetilan palvelimen versio?

 1. Käynnistä koetilan palvelin
 1. Mene pääteikkunaan (`verkko/nätet`)
 1. Paina Ctrl-Shift-T ja saat uuteen välilehteen pääteikkunan
 1. Anna komento `sudo blkid /dev/sda2`
 1. `LABEL`-arvo kertoo palvelimen version, jota voit verrata [muutoslokin](https://www.abitti.fi/fi/paivitykset/parannukset/digabios-palvelintikku-opiskelijan-tikku/) versiotietoihin

## Varapalvelin ei näytä synkronoinnin kestoa

Olen käynnistänyt synkronoinnin palvelimen ja varapalvelimen välillä. En kuitenkaan näe synkronoinnin kestoa. Odotan näkeväni tämän:

[[images/faq-ktp/drbd_eta_shown.png]]

Näen kuitenkin vain tämän:

[[images/faq-ktp/drbd_eta_missing.png]]

Tässä on nyt käynyt niin, että synkronointi on jo valmistunut. Ennustettu kesto näytetään vain kun synkronointi on kesken.

Voit aloittaa synkronoinnin alusta näin:
 * Tikkupalvelin: Kirjoita joko palvelimen tai varapalvelimen tikku uudelleen. Kun palvelinparin jompi kumpi tikku muuttuu, synkronointi käynnistyy alusta.
 * Virtuaalipalvelin: Palauta joko palvelin tai varapalvelin alkutilaansa Naksulla: Näytä hallintaominaisuudet > Poista kokeet.

## Miten lähetän Abitti-tuelle palvelimen lokit?

Lokitietoja saatetaan pyytää jonkin ongelmatapauksen selvittelyn yhteydessä.

### Tikkupalvelimen ohje

 1. Varmista, että palvelimessa on vain yksi tikku (eli palvelintikku).
 1. Siirry KTP:lla terminaali-ikkunaan (klikkaa yläpalkin tekstiä "verkko/nätet")
 1. Avaa uusi välilehti painamalla Shift+Ctrl+T
 1. Liitä palvelimeen normaali USB-tikku, joka on formatoitu Windowsissa. Kokeiden siirtämisessä käytettävä siirtotikku käy.
 1. Tee palvelimen lokitiedoista tiedostopaketti antamalla komento `tar cvzf /tmp/logit.tgz /var/log/every*`
 1. Kopioi lokipaketti USB-tikulle: `cp /tmp/logit.tgz /media/usb1/`
 1. Poista lokipaketti koneelta: `rm /tmp/logit.tgz`
 1. Lähetä YTL:lle siirtotikulta löytyvä lokipaketti `logit.tgz`

### Virtuaalipalvelimen ohje

 1. Siirry KTP:lla terminaali-ikkunaan (klikkaa yläpalkin tekstiä "verkko/nätet")
 1. Avaa uusi välilehti painamalla Shift+Ctrl+T
 1. Tee palvelimen lokitiedoista tiedostopaketti antamalla komento `tar cvzf /tmp/logit.tgz /var/log/every*`
 1. Kopioi lokipaketti isäntäkoneen ktp-jako -hakemistoon: `cp /tmp/logit.tgz /media/usb1/`
 1. Poista lokipaketti koneelta: `rm /tmp/logit.tgz`
 1. Lähetä YTL:lle ktp-jako -hakemistosta löytyvä lokipaketti `logit.tgz`
