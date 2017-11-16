# Molemmat alustat: uuden version asennus

**Varoitus!** Vaiheen 1 suorittaminen tyhjentää vanhan virtuaalikoneen sisällön. Se poistaa palvelimelta kaikki aiemmin pidettyjen kokeiden tiedot.

 1. Tuhoa vanha virtuaalikone ajamalla ktp-hakemistossa terminaali-ikkunassa/komentokehotteessa:

```
vagrant destroy -f
```

 2. Päivitä vagrant-box ajamalla ktp-hakemistossa:

```
vagrant box update
```

 3. Poista turhat vanhat versiot (säästää levytilaa) ajamalla:

```
vagrant box prune
```

 4. Hae uusin versio http://static.abitti.fi/usbimg/qa/vagrant/Vagrantfile hakemistoon `ktp`

 5. Luo uusi virtuaalikone ajamalla `ktp`-hakemistossa:

```
vagrant up
```
