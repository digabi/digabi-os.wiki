# Ohjeet Abitti-kokelasimagen asentamiseksi tikuttomasti koneeseen

1. **HUOMAUTUS! Tämä ohje on kokeellinen. Emme tue tätä kokoonpanoa esim. Abitti-tuen kautta.**

1. **HUOMAUTUS! Tämän ohjeen asentama image ei ole luotettavuusmielessä yhtä turvallinen kuin tikullinen Abitti-image. Tämän ratkaisun käyttö ylioppilaskokeessa ei ole sallittua. Kurssikokeessa käyttö vain kokeenjärjestäjän luvalla.**

## Kahden kovalevyn ratkaisu

Tässä ohjeessa asennetaan koneeseen, jossa on Linux Ubuntu -käyttöjärjestelmä, rinnalle Abitti-kokelaan-tikkuimage, siten että se on kiinteästi koneeseen asennettu. Tässä kokoonpanossa koneessa on kaksi levyä.
Toinen levy voi olla esim. M.2-ssd-levy SATA-levyn rinnalla. 2. kovalevy jätetään tässä ohjeessa vain Abitin käyttöön, joten se voi olla kooltaan hyvin pieni (esim. 16 Gt).

### Kopioidaan Abitti USB-image uudelle levylle
* kirjoita kokelaan Abitti-tikku
* kopioi tikku levylle seuraavalla komennolla `dd if=/dev/sdd of=/dev/sdb bs=4M` olettaen, että tikkusi on laitteena /dev/sdd ja levysi /dev/sdb. Huom! Komento tuhoaa kohdelevyn kaikki tiedot mukaanlukien partitiointitaulut.

### Asennetaan GRUB-käynnistin, jotta voit käynnistää levysi
* Asenna Grub-käynnistys valikkoon Abitti-niminen komento
`gedit admin:///etc/grub.d/40_abitti`
* Lisää seuraavat rivit tiedostoon:
```
menuentry 'Abitti' {
    insmod chain
    set root='(hd1)'
    chainloader +1
}
```
  Voit tarkistaa Grubin käynnistysvalikosta käskyllä `c` ja `ls` käytössä olevat kovalevyt. Tässä oletetaan, että bootattava levy on 2. laitteessa.
* Päivitetään Grubin valikko
`sudo update-grub`

### Abitin päivittäminen
Abitti päivitetään ajamalla komento `dd if=/dev/sdd of=/dev/sdb bs=4M` olettaen, että poltettu tikkusi on laitteena /dev/sdd ja levysi /dev/sdb. Huom! Komento tuhoaa kohdelevyn kaikki tiedot mukaanlukien partitiointitaulut.