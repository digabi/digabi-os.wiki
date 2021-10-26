# Ohjeet Abitti-opiskelijanlevynkuvan asentamiseksi tikuttomasti koneeseen

**Ennen levynkuvan asentamista koneen sisäiselle levylle huomioi seuraavat asiat:**
 * Näille menetelmille ei anneta käyttäjätukea YTL:stä esim. Abitti-tuen kautta.
 * Jos käytät koneen sisäiselle levylle asennettu Abittia kurssikokeissa, varmista koneen käynnistyminen myös USB-tikulta. **Koneen sisäiselle levylle asennettua Abittia ei voi käyttää ylioppilaskokeessa.**

## Abitti koneen varsinaisen käyttöjärjestelmän levyjärjestelmässä

Tässä ohjeessa
 * kerrotaan, miten Abitin levynkuvasta purettavat tiedostot asennetaan koneen ensisijaisen käyttöjärjestelmän (esim. Windows 10 tai Linux) tiedostojärjestelmään
 * annetaan esimerkkejä koneen bootloaderin konfiguroinnista siten, että se voi ladata ensisijaisen käyttöjärjestelmän lisäksi Abitin

Huom! Tällä hetkellä jaettavassa Abitti-versiossa ABITTI2140K ei ole tukea Abitin käynnistämiselle NTFS-levyjärjestelmältä. Tämä ominaisuus lisätään seuraavaan Abitti-versioon.

### Asennustiedostojen hakeminen Linuxissa ja Windowsissa (WSL)

Ensimmäisessä vaiheessa Abitti-levynkuvasta haetaan ensijaiseen käyttöjärjestelmään (Linux, Windows) kopioitavat tiedostot. Nämä vaiheet on tehtävä aina uuden Abitti-version julkistamisen yhteydessä.

Alla oleva skripti lataa uusimman levynkuvan ja purkaa sieltä tarvittavat tiedostot live-hakemistoon.

Skripti toimii useimmissa Linuxeissa ja Windowsin WSL:ssa.

 1. Asenna 7zip Linuxiin tai Windowsin WSL-tilaan.\
   `$ sudo apt install p7zip-full`

 1. Aja seuraava skripti Linuxissa tai Windowsin WSL-tilassa:
   ```
   #!/bin/bash 

   ABITTI_URL=http://localhost:8080/koe-etcher.zip 
   TEMP_PATH=`mktemp -d` 
   CURRENT_PATH=`pwd` 

   if [ -d $CURRENT_PATH/live/ ]; then 
     echo "You already have $CURRENT_PATH/live/" 
     echo "Remove it and re-run $0" 
     exit 1 
   fi 

   if [ -z "$1" ]; then 
     # Download koe-etcher.zip 
     wget -O $TEMP_PATH/koe-etcher.zip $ABITTI_URL 
     if [ $? -ne 0]; then 
       echo "Failed to download $ABITTI_URL. Exit code: $?" 
       exit 1 
     fi 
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

   # Copy live/ to current directory 
   cd $CURRENT_PATH 
   mv $TEMP_PATH/live/ . 

   # Clean up 
   rm -fR $TEMP_PATH
   ```

Hakemisto `live/` sisältää nyt kaikki Abitin tarvitsemat tiedostot. Ne on kopioitava koneen sisäisen levyn jollekin levyosiolle hakemistoon `/live` (siis levyn juureen). Osion tiedostojärjestelmä voi olla esim. VFAT, ext2-4 tai NTFS. Abitin päivitys uuteen versioon tarkoittaa `live/` -hakemiston korvaamista uuden version levynkuvasta puretulla hakemistolla.

### Abitti koneen ensisijaisen Ubuntu/Debian Linux -käyttäjärjestelmän rinnalla (Grub)

 1. Kopioidaan hakemisto `./live` Linuxin `/live` -hakemistoksi\
    `$ sudo mv ./live /live`

    Abitin Linux etsii käynnistyessään tiedostoja hakemistosta `/live`, joten nimellä on tässä tapauksessa väliä. 

 1. Lisätään Grubiin tiedosto Abitti-käynnistysvaihtoehdolle
    ```
    $ sudo touch /etc/grub.d/11_abitti 
    $ sudo a+x /etc/grub.d/11_abitti
    ```

 1. Päivitetään Abitti-käynnistysvaihtoehdon määrittelyt
    ```
    $ sudo cat <<EOF  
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

## Kahden kiintolevyn ratkaisu

Tässä ohjeessa asennetaan Linux Ubuntu -käyttöjärjestelmän rinnalle Abitti-opiskelijan-tikkuimage, siten että se on koneen toisella kovalevyllä. Tässä kokoonpanossa koneessa on siis kaksi kiintolevyä.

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