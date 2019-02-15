# FAQ

## Miten näen mikä on koetilan palvelimen versio?

 1. Käynnistä koetilan palvelin
 1. Mene pääteikkunaan (`verkko/nätet`)
 1. Paina Ctrl-Shift-T ja saat uuteen välilehteen pääteikkunan
 1. Anna komento `sudo blkid /dev/sda2`
 1. `LABEL`-arvo kertoo palvelimen version, jota voit verrata [muutoslokin](https://www.abitti.fi/fi/paivitykset/parannukset/digabios-palvelintikku-opiskelijan-tikku/) versiotietoihin