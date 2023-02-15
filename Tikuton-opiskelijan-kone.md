# Ohjeet Abitti-opiskelijanlevynkuvan asentamiseksi tikuttomasti koneeseen

**Ennen levynkuvan asentamista koneen sisäiselle levylle huomioi seuraavat asiat:**
 * Näille menetelmille ei anneta käyttäjätukea YTL:stä esim. Abitti-tuen kautta.
 * Jos käytät koneen sisäiselle levylle asennettu Abittia kurssikokeissa, varmista koneen käynnistyminen myös USB-tikulta. **Koneen sisäiselle levylle asennettua Abittia ei voi käyttää ylioppilaskokeessa.**

## Abitti samalla levyllä kuin koneen ensisijainen käyttöjärjestelmä

Tässä ohjeessa
 * kerrotaan, miten Abitin levynkuvasta purettavat tiedostot asennetaan koneen ensisijaisen käyttöjärjestelmän (esim. Windows 10/11 tai Linux) tiedostojärjestelmään
 * annetaan esimerkkejä koneen bootloaderin konfiguroinnista siten, että se voi ladata ensisijaisen käyttöjärjestelmän lisäksi Abitin

Erilaisia konfigurointivaihtoehtoja on useita:
 * Windowsin rinnalle asennettaessa suositeltava vaihtoehto on *Abitti ensisijaisen Windows 11-käyttöjärjestelmän rinnalla (EFI)*. Silloin Windowsin omiin käynnistysrutiineihin ei tarvitse koskea.
 * Linuxin rinnalle asennettaessa voidaan soveltaa ohjetta *Abitti ensisijaisen Ubuntu/Debian Linux -käyttäjärjestelmän rinnalla (Grub)* tai soveltaa Windows 11 -ohjetta.

### Asennustiedostojen hakeminen Linuxissa ja Windowsissa (WSL)

Ensimmäisessä vaiheessa Abitti-levynkuvasta haetaan ensijaiseen käyttöjärjestelmään (Linux, Windows) kopioitavat tiedostot. Nämä vaiheet on tehtävä aina uuden Abitti-version julkistamisen yhteydessä.

Alla oleva skripti lataa uusimman levynkuvan ja purkaa sieltä tarvittavat tiedostot live-hakemistoon.

Skripti toimii useimmissa Linuxeissa ja Windowsin WSL:ssa.

 1. Asenna 7zip Linuxiin tai Windowsin WSL-tilaan.\
   `$ sudo apt install p7zip-full`

 1. Aja seuraava skripti Linuxissa tai Windowsin WSL-tilassa:
   ```
  #!/bin/bash

  TEMP_PATH=`mktemp -d`
  CURRENT_PATH=`pwd`

  if [ -d $CURRENT_PATH/live/ ]; then
    echo "You already have $CURRENT_PATH/live/"
    echo "Remove it and re-run $0"
    exit 1
  fi

  if [ -d $CURRENT_PATH/efi/ ]; then
    echo "You already have $CURRENT_PATH/efi/"
    echo "Remove it and re-run $0"
    exit 1
  fi

  if [ -z "$1" ]; then
    echo "Missing path to koe-etcher.zip"
    echo "usage: $0 path/to/koe-etcher.zip"
    exit 1
  else
    echo "Using $1 as koe-etcher.zip"
    cp $1 $TEMP_PATH/koe-etcher.zip
  fi

  cd $TEMP_PATH

  # Unzip and verify checksum
  7z x koe-etcher.zip
  if [ $? -ne 0 ]; then
    echo "Failed to unzip $TEMP_PATH/koe-etcher. Exit code: $?"
    exit 1
  fi

  cd ytl
  echo "Verifying integrity of the downloaded disk image"
  sha256sum -c koe.img.sha256
  if [ $? -ne 0 ]; then
    echo "sha256sum of the downloaded image $TEMP_PATH/ytl/koe.img is corrupted"
    exit 1
  fi

  # Unzip disk partitions
  cd ..
  7z -aou x ytl/koe.img

  # Unzip live/
  7z x primary_1.img live/

  # Unzip efi/
  7z x -oefi/ primary.img

  # Copy live/ to current directory
  cd $CURRENT_PATH
  mv $TEMP_PATH/live/ .
  mv $TEMP_PATH/efi/ .

  # Clean up
  rm -fR $TEMP_PATH
  ```
  Vaihtoehtoinen esimerkinomainen menettely Windows-koneella ilman WSL-tilaa, kun koneelle on asennettu [7-zip](https://www.7-zip.org/):
  ```
  "\Program Files\7-Zip\7z.exe" x koe-etcher.zip
  "\Program Files\7-Zip\7z.exe" -aou x ytl\koe.img
  "\Program Files\7-Zip\7z.exe" x 1.primary.fat
  "\Program Files\7-Zip\7z.exe" x -oefi\ 0.primary.img
  ```
   
Hakemisto `live/` sisältää nyt kaikki Abitin tarvitsemat tiedostot. Ne on kopioitava koneen sisäisen levyn jollekin levyosiolle hakemistoon `/live` (siis levyn juureen). Osion tiedostojärjestelmä voi olla esim. VFAT tai ext2-4 (NTFS ei toimi lokakuun 2022 jälkeen julkaistuilla Abitti-versioilla). Abitin päivitys uuteen versioon tarkoittaa `live/` -hakemiston korvaamista uuden version levynkuvasta puretulla hakemistolla.

Hakemisto `efi/` sisältää EFI-osiolle kopioitavat tiedostot. Näitä tarvitaan, jos käynnistettävä käyttöjärjestelmä valitaan koneen EFI-valikolla.

### Abitti ensisijaisen Windows 11-käyttöjärjestelmän rinnalla (EFI)

Tässä ohjeessa kaikki Abitin tarvitsemat tiedostot kirjoitetaan koneen levylle tehtävään uuteen levyosioon. Käynnistettävän käyttöjärjestelmän valinta tehdään koneen omassa EFI-valikossa. Tämä valikko on sama, mistä kone bootataan USB-muistilta.

Tämä vaihtoehto sopii Abitin asentamiseksi Windows 11:n rinnalle, koska
 * EFI käynnistää Windows 11:n SecureBoot-moodissa (Grubia käytettäessä näin ei tapahdu)
 * Windows 11 -osio voi olla kryptattu

  1. Uuden osion luominen

     Pienennä C-asemaa, jotta saat tilaa kryptaamattomalle levyosiolle Abittia varten.

      * `Disk Management`
      * C > klikkaa oikealla > `Shrink Volume`
      * `Enter the amount of space to shrink in MB`: `16342` (vastaa 16 gigan USB-muistia)
      * `Shrink`

     Nyt näet hallinnassa uuden osion (`Unallocated`). Tee sille FAT-levyjärjestelmä ja anna sille vapaa levyasemakirjain (esimerkissä E):
      * `Unallocated` > klikkaa oikealla > `New Simple Volume`
      * `Assign the following drive letter`: `E` (tämä voi olla mikä tahansa)
      * `Format this volumen with the following settings`:
        *  `File system`: `FAT` (NTFS ei toimi lokakuun 2022 jälkeen julkaistuilla Abitti-versioilla)
        *  `Volume label`: `Abitti` (tämä voi olla mikä tahansa)
        *  `Perform a quick format`: valittuna
        * `Enable file and folder compression`: ei valittuna

  1. Kopioi Abitti-levynkuva paikalleen

     Varsinainen Abitti on hakemiston `live` sisältämissä tiedostoissa. Saat `live`-hakemiston tiedostot yllä olevien ohjeiden mukaan.

     `live`-hakemiston sisältämien tiedostojen päivitys päivittää Abitin.
       * Kopioi `live` -hakemisto tekemällesi uudelle levylle (esimerkissä `E:`). Hakemiston on oltava levyn juuressa ja sen nimen on oltava nimenomaan `live`.

  1. Kopioi EFI-käynnistystiedostot paikalleen

     Koneen EFI-osiolle asennetaan grub, joka lataa Abitin. `efi`-hakemisto puretaan tikulta samalla prosessilla kuin `live`. Tämä ei päivity kovin usein, mutta jos skriptaat asennusta, päivitä nämäkin joka kerran varmuuden vuoksi.

      * Avaa admin command prompt
      * `mountvol p: /s` (Kytkee koneen EFI-osion tiedostojärjestelmään. P voi olla mikä tahansa vapaa levyasemakirjain)
      * `p:`
      * `cd EFI`
      * `mkdir Abitti`
      * Kopioi `efi\EFI\BOOT`-hakemiston neljä tiedostoa äsken tekemääsi `Abitti`-hakemistoon, esim. `xcopy e:efi\EFI\BOOT\* Abitti\`

  1. Lisätään käynnistysvaihtoehto EFI:lle

     Tässä vaiheessa kerrotaan EFI:lle, että `efi`-hakemistossa on uusi käynnistysvaihtoehto ([lähde](https://askubuntu.com/questions/744697/i-need-to-see-the-bcdedit-for-a-windows10-ubuntu-install-both-by-wubi-and-by-sep)).

     * `bcdedit /copy {bootmgr} /d "Abitti"` (`"Abitti"` näkyy käyttäjälle käynnistysvalikossa)
     * Komento palauttaa UUID:n, joka sijoitetaan jatkossa `GUID`-merkkijonon tilalle
     * `bcdedit /set {GUID} path \EFI\Abitti\boox64.efi`
     * `bcdedit /set {fwbootmgr} displayorder {GUID} /addlast`


### Abitti ensisijaisen Ubuntu/Debian Linux -käyttäjärjestelmän rinnalla (Grub)

 1. Kopioidaan hakemisto `./live` Linuxin `/live` -hakemistoksi\
    `$ sudo mv ./live /live`

    Abitin Linux etsii käynnistyessään tiedostoja hakemistosta `/live`, joten nimellä on tässä tapauksessa väliä. Ohjeet hakemiston `./live/` luomiseksi ovat Asennustiedostojen hakeminen -kohdasssa.

 1. Lisätään Grubiin tiedosto Abitti-käynnistysvaihtoehdolle
    ```
    $ sudo touch /etc/grub.d/11_abitti
    $ sudo a+x /etc/grub.d/11_abitti
    ```

 1. Päivitetään Abitti-käynnistysvaihtoehdon määrittelyt
    ```
    $ sudo bash -c "cat >/etc/grub.d/11_abitti" <<EOF
    menuentry 'Abitti' {
      search -s root -f /live/grub/grub.cfg
      configfile /live/grub/grub.cfg
    }
    EOF
    ```

 1. Päivitä Grubin asetukset:\
    `$ sudo update-grub`

Uudelleenkäynnistyksen jälkeen pitäisi näkyä käynnistysvalikko ja siinä yhtenä vaihtoehtona “Abitti”.

Mikäli käynnistysvalikkoa ei näy voit kokeilla painaa ESC-näppäintä koneen käynnistyessä tai päivittää Grubin asetuksia niin, että valikko näytetään aina. Aja tässä tapauksessa:

```
$ sudo sed s/GRUB_TIMEOUT/#GRUB_TIMEOUT/g -i /etc/default/grub
$ sudo update-grub
```

### Abitti ensisijaisen Windows 10 -käyttöjärjestelmän rinnalla (Grub)

Tässä esimerkissä korvataan Windowsin oma bootloader (Windows Boot Manager) avoimen lähdekoodin Grub-bootloaderilla, joka käynnistää joko Windowsin tai Abitin.

Vaihtoehdossa Windows ei käynnisty SecureBootilla, joten tämä ohje ei sovi Windows 11:n käyttöön. Ohjeessa Abitti-tiedostot ('live'-hakemisto) sijoitetaan Windowsin C-asemalle, jolloin C-asema ei voi olla salattu.

 1. Kopioidaan `./live/` hakemisto jonkin levyjärjestelmän juureen, yleensä hakemistoon `C:\`. Abitin Linux etsii käynnistyessään tiedostoja hakemistosta `/live`, joten nimellä on tässä tapauksessa väliä. Ohjeet hakemiston `./live/` luomiseksi ovat Asennustiedostojen hakeminen -kohdasssa.

 1. Tee Grubin asetushakemisto `grub.cfg` jonkin levyjärjestelmän juuressa olevaan grub-hakemistoon, yleensä `C:\grub\grub.cfg`.
    Asetustiedoston sisältö riippuu koneen konfiguraatiosta. Tässä esimerkki tiedoston minimisisällöksi, kun käytetään EFI-boottia:
    ```
    menuentry 'Windows' {
      search -s root -f /EFI/Microsoft/Boot/bootmgfw.efi
      chainloader /EFI/Microsoft/Boot/bootmgfw.efi
      boot
    }

    menuentry 'Abitti' {
      search -s root -f /live/grub/grub.cfg
      configfile /live/grub/grub.cfg
    }
    ```

    Windows-konfiguraatio pyrkii ensin etsimään levyosion, joka sisältää Windowsin bootloaderin ja käynnistämään sen.

    Abitti-konfiguraatio pyrkii samoin etsimään levyjärjestelmän, jossa on tiedosto `/live/grub/grub.cfg`. Kun se löytyy, sitä käytetään uutena grubin konfiguraatiotiedostona.

    Käynnistysvaihtoehtojen muokkauksen suoraan käynnistysvalikossa voi estää suojaamalla ne salasanalla. Lisätietoja [grubin ohjeista](https://www.gnu.org/software/grub/manual/grub/html_node/Authentication-and-authorisation.html#Authentication-and-authorisation).

 1. Lataa grub-for-windows (https://ftp.gnu.org/gnu/grub/, esim. “grub-2.06-for-windows.zip”) ja pura se haluamaasi sijaintiin. Tämän hakemiston sijaintia tarvitaan vain bootloaderin asennuksen ajan eli seuraavassa vaiheessa.

 1. Asenna Grub.

    Tässä on ainakin kaksi vaihtoehtoa riippuen siitä, käynnistetäänkö kone EFI:llä vai Lecagy Bootilla (BIOS). Esimerkkilaitteen Windows käynnistetään EFI:llä, joten asennetaan grub 64-bittisenä EFI-versiona.
    * Avaa Windowsissa Administrator Command Prompt.
    * Kytke koneen EFI-osio tiedostojärjestelmään. Voit korvata P:n millä tahansa vapaalla levyasemalla.\
      `mountvol p: /s`
    * Siirry hakemistoon, johon purit `grub-for-windows` -paketin. Asenna grubin EFI-versio:\
      `grub-install.exe --boot-directory=c:\ --efi-directory=p: --target=x86_64-efi`
      * `--boot-directory` viittaa hakemistoon, johon grub asentaa tiedostojaan. Tässä tapauksessa tiedostot asentuvat hakemistoon `C:̈́\grub`, jossa `grub.cfg` sijaitsee.

      Tämän jälkeen koneen EFI-käynnistysvaihtoehtoihin ilmestyy Windows Boot Managerin lisäksi grub.

    Jos koneessa ei ole EFI-käynnistystä, voit asentaa grubin Legacy/MBR/BIOS-versiona.
    * Avaa Administrator Command Prompt.
    * Asenna grubin Legacy/BIOS-versio:\
      `grub-install.exe --boot-directory=c:\ --target=i386-pc //./PHYSICALDRIVE0`
      * `--boot-directory` viittaa hakemistoon, johon grub asentaa tiedostojaan. Tässä tapauksessa tiedostot asentuvat hakemistoon `C:̈́\grub`, jossa `grub.cfg` sijaitsee.
      * `//./PHYSICALDRIVE0` viittaa koneen ensimmäiseen sisäiseen levyyn (ei siis levyosioon), jonka MBR:lle Grub asentuu.
      * Muuta `grub.cfg`:ssa olevaa Windows-määrittelyä seuraavasti:
        ```
        menuentry 'Windows' {
          search -s root -f /Windows
          chainloader +1
          boot
        }
        ```


 1. Korvaa Windows Boot Manager Grubilla (EFI)

    Jos asensit EFI-käynnistyvaihtoehdon, vaihda koneen BIOS/UEFI-asetuksista Grubin prioriteetti Windows Boot Managerin edelle. Ikävä kyllä YTL:n tiedossa ei ole Windows-komentorivityökalua, jolla voi muokata EFI-käynnistysjärjestystä.

    Muutoksen jälkeen EFI lataa grubin, joka esittää käyttäjälle tiedostossa `/grub/grub.cfg` rakennetun valikon.

 1. Rajoita käyttäjien oikeuksia

    Käyttäjien ei tarvitse nähdä saati päästä muokkaamaan hakemistoja `c:\grub` ja `c:\live`.

## Abitti ensisijaisen käyttöjärjestelmän rinnalla omalla kiintolevyllään

Jos koneessa on kaksi fyysistä levyä, voidaan Abitti asentaa myös omalle levylleen. Toinen levy voi olla esim. M.2-ssd-levy ensisijaisen käyttöjärjestelmän sisältävän SATA-levyn rinnalla. Toinen kiintolevyn jätetään tässä ohjeessa vain Abitin käyttöön, joten se voi olla kooltaan hyvin pieni (esim. 16 Gt).

Asennus tehdään kuten yllä:
 * rinnakkaiselle levylle tehdään levyjärjestelmä, jota ensisijainen käyttöjärjestelmä tukee (esim. ext4 tai FAT)
 * levyjärjestelmälle tehdään hakemistot `/grub` ja `/live`, joihin luodaan yllä olevan ohjeen mukainen sisältö
 * bootloader konfiguroidaan yllä olevan ohjeen mukaisesti

Abitin päivitys uuteen versioon tarkoittaa `live/` -hakemiston korvaamista uuden version levynkuvasta puretulla hakemistolla. Toisen levyn sisältämän levyjärjestelmän on oltava kytkettynä vain päivityksen aikana.
