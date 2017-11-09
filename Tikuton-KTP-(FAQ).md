# FAQ ongelmatilanteiden varalta

## Couldn't open file /xxx/yyy/ktp/base

Saat seuraavankaltaisen virheilmoituksen, kun sanot `vagrant up`:

```
$ vagrant up
Bringing machine 'default' up with 'virtualbox' provider...
==> default: Box 'base' could not be found. Attempting to find and install...
    default: Box Provider: virtualbox
    default: Box Version: >= 0
==> default: Box file was not detected as metadata. Adding it directly...
==> default: Adding box 'base' (v0) for provider: virtualbox
    default: Downloading: base
An error occurred while downloading the remote file. The error
message, if any, is reproduced below. Please fix this error and try
again.

Couldn't open file /xxx/yyy/ktp/base
```
Tarkista, että ohjeiden mukaan kotihakemistoon (Linux: `~/ktp`, Windows: `C:\Users\yourusername\ktp`) tekemässä hakemistossa on tiedosto `Vagrantfile`. Varmimmin näet tämän antamalla komentoriviltä komennon `dir`. Jos tiedostoa ei ole, lataa se uudelleen asennusohjeen mukaisesti.

 * Jotkut selaimet lisäävät tiedoston perään itse päätteen `.txt`. Jos tiedoston perässä on tämä pääte, nimeä se uudelleen: `ren Vagrantfile.txt Vagrantfile`
 * Voit myös yrittää poistaa hakemiston `.vagrant` alihakemistoineen: `del /s /q .vagrant`

## The host path of the shared folder is missing: ~/ktp-jako

Olet tehnyt jakokansion `ktp-jako` jonnekin muualle kuin kotihakemiston alle. Linuxissa pääset kotihakemistoosi kirjoittamalla komentoriville `cd`. Windowsissa näet kotihakemiston polun kirjoittamalla `echo %HOMEDRIVE%%HOMEPATH%`.

