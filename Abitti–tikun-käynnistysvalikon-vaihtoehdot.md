Jos kokelaan tietokone, tai sen lisälaitteet, kuten langaton verkkokortti tai näyttö, eivät toimi ylimmällä vaihtoehdolla, kannattaa kokeilla kaikki käynnistysvaihtoehdot läpi ylhäältä alas. 

Kokelaan tikkua käynnistettäessa näytetään seuraava valikko käynnistysvaihtoehtoja versiolla `ABITTI2003R`

| Käynnistysvaihtoehto | Kernel    |        |
|----------------------|-----------|--------|
| Barium               | 5.3*      | *)     |
| Holmium              | 5.3*      | *),1)  |
| Helium               | 5.3*      | *),2)  |
| Palladium            | 4.19, LTS |        |
| Stannum              | 4.19, LTS | 3)     |
| Stibium              | 4.19, LTS | 1)     |
| Tellerium            | 4.19, LTS | 1), 3) |
| Ruthenium            | 4.14, LTS |        |
| Argentum             | 4.14, LTS | 3)     |
| Cadmia               | 4.14, LTS | 1)     |
| Indicum              | 4.14, LTS | 1), 3) |
| Gallium              | 4.9, LTS  |        |
| Germanium            | 4.9, LTS  | 3)     |
| Arsenicum            | 4.9, LTS  | 1)     |
| Rubidium             | 4.9, LTS  | 1), 3) |

Käytettävän Linux-kernelin lisäksi erot ovat seuraavat

`1)` vaihtoehtoinen näytönohjainkonfiguraatio, pakota käyttämään VESA-ajureita;

`2)` IVRS-taulukorjaus, joka mahdollistaa tiettyjen koneiden käynnistämisen;

`3)` vaihtoehtoinen Broadcomin WLAN-piirien ajurikonfiguraatio; 

`*)` Uudemmissa kerneleissä ei ole enää Broadcomin vanhempaa ajuria mukana, vain uudempi avoin ajuri. Vanhempi suljetun lähdekoodin Broadcom-ajuri ei ole yhteensopiva uudempien Linux-kernelien kanssa.

LTS-kernelit ovat nk. Long term support -kerneleitä, jotka pysyvät tikun käynnistysvaihtoehdoissa pidemmän aikaa. Nämä käynnistysvaihtoehtojen toimivuuden pitäisi siten pysyä hyvin stabiileina. 
Uusimmat kernel-versiot, päivittyvät kernel-julkaisutahdin mukana. Tämä tarkoittaa, että päivitykset tikkujen välillä LTS-kerneleissä ovat pienempiä.