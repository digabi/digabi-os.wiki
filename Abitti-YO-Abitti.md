# Abitti-KTP:n korvaaminen yo-KTP:lla (ja päinvastoin)

Varoitus! Nämä työvaiheet tuhoavat aiemman virtuaalikoneen, mukaanlukien kaikki palvelimella olevat koesuoritukset.

Tässä ohjeessa kerrotaan miten Abitin koetilan palvelimen tilalle asennetaan ylioppilaskokeessa käytettävä koetilan palvelin ja päinvastoin. Tämä menettely on toistettava sekä koetilan palvelimella että varapalvelimella.

Palvelimen vaihtaminen alkaa oikean `Vagrantfile`-tiedoston hankinnalla. Tämä tiedosto sisältää tiedot virtuaalikoneesta Vagrantille.

 * Abitti-kokeiden `Vagrantfile` löytyy käyttöjärjestelmäkohtaisista asennusohjeista ([Linux](Tikuton-KTP-(Ubuntu)), [Windows](Tikuton-KTP-(Windows)))
 * Ylioppilaskokeiden `Vagrantfile` löytyy tutkintopalvelusta eli samasta paikasta, josta koetehtävät ladataan

Työvaiheet tehdään samalla tunnuksella, joilla virtuaalikoneet on asennettu. Varmista, että palvelimella on toimiva internet-yhteys.

Huomaa, että ohjeen vaiheet 1-2 tehdään vanhan `Vagrantfile`-tiedoston ollessa `ktp`-hakemistossa. Tiedosto korvataan uudella vasta vaiheessa 3. Vaihe 4 tehdään uudella `Vagrantfile`-tiedostolla.

1. Mene komentorivillä (Linux: terminal, Windows: Command Prompt) kotihakemistossa olevaan hakemistoon `ktp`.

Windows:
```
%HOMEDRIVE%
cd %HOMEPATH%\ktp
```
Linux:
```
cd ~/ktp
```
2. Anna seuraavat komennot:
```
vagrant destroy -f
vagrant box update
vagrant box prune
```
Ensimmäinen komento tuhoaa virtuaalikoneen, toinen päivittää sen ja kolmas poistaa turhat versiot levytilan säästämiseksi.

3. Tähän saakka `ktp`-hakemistossa oleva `Vagrantfile` on kuulunut edelliselle virtuaalikoneelle. Kopioi nyt uusi `Vagrantfile` kotihakemistossasi olevaan `ktp`-hakemistoon.

4. Käynnistä uusi virtuaalikone normaalisti:
```
vagrant up
```
Odota levynkuvan latausta ja anna palvelimen lopulta käynnistyä normaalisti. Sammuta palvelin virtuaalikoneen näytön oikeasta ylänurkasta.

Jos olet asentanut koetilan palvelimen tai varapalvelimen ylioppilaskoetta varten, katkaise lopuksi internet-yhteys. Abitti-kokeen koetilan palvelimessa voit halutessasi pitää myös internet-yhteyttä.

