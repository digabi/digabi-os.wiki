# Ohjeet Abitti-opiskelijanlevynkuvan asentamiseksi tikuttomasti koneeseen

1. **HUOMAUTUS! Tämä ohje on kokeellinen. Emme tue tätä kokoonpanoa esim. Abitti-tuen kautta.**

1. **HUOMAUTUS! Tämän ohjeen asentama image ei ole luotettavuusmielessä yhtä turvallinen kuin tikullinen Abitti-image. Tämän ratkaisun käyttö ylioppilaskokeessa ei ole sallittua.**

## Kahden kiintolevyn ratkaisu

Tässä ohjeessa asennetaan Linux Ubuntu -käyttöjärjestelmän rinnalle Abitti-opiskelijan-tikkuimage, siten että se on kiinteästi koneeseen asennettu. Tässä kokoonpanossa koneessa on kaksi kiintolevyä.
Toinen levy voi olla esim. M.2-ssd-levy SATA-levyn rinnalla. Toinen kiintolevyn jätetään tässä ohjeessa vain Abitin käyttöön, joten se voi olla kooltaan hyvin pieni (esim. 16 Gt).

### Kopioidaan Abitti USB-image uudelle levylle
1. Kirjoita opiskelijan Abitti-tikku.
2. Kopioi tikku levylle seuraavalla komennolla `dd if=/dev/sdX of=/dev/sdY bs=4M` olettaen, että tikkusi on laitteena /dev/sdX (esim. /dev/sdd) ja levysi /dev/sdY (esim. /dev/sdb). Huom! Komento tuhoaa kohdelevyn kaikki tiedot mukaan lukien osiotaulut.

### Asennetaan GRUB-käynnistin
* Asenna Grub-käynnistysvalikkoon 'Abitti'-niminen komento
`gedit admin:///etc/grub.d/40_custom`
* Lisää seuraavat rivit tiedostoon:
```
menuentry 'Abitti' {
    insmod chain
    set root='(hd1)'
    chainloader +1
}
```
  Voit tarkistaa Grubin käynnistysvalikosta käskyllä `c` ja `ls` käytössä olevat kiintolevyt. Tässä oletetaan, että bootattava levy on toisena laitteena.
* Päivitetään Grubin valikko
`sudo update-grub`

### Abitin päivittäminen
Abitti päivitetään ajamalla komento `dd if=/dev/sdX of=/dev/sdY bs=4M` olettaen, että poltettu tikkusi on laitteena /dev/sdX (esim. /dev/sdd) ja levysi /dev/sdY (esim. /dev/sdb). Huom! Komento tuhoaa kohdelevyn kaikki tiedot mukaan lukien osiotaulut.