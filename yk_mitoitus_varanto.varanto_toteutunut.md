Taulu, joka sisältää tietyllä aikavälillä tapahtuneiden varannon muutosten toteutuman. Ks. myös [Tampereen vireille tulleiden ja hyväksyttyjen yleiskaavojen kaavavaranto aineiston -metatietokuvaus](http://www.paikkatietohakemisto.fi/geonetwork/srv/eng/catalog.search#/metadata/bb7a7912-fe1c-4797-83aa-26fbe58d0b54), koska taulujen yk_mitoitus_varanto.varanto_arvio ja yk_mitoitus_varanto.varanto_toteutunut -määrittely pohjautuu siihen.

Sarake            |      Tyyppi       | Kuvaus | Vaadittu
------------------------------|-------------------|--------|----------
id                           | uuid              | Uniikki ID tietokannassa, esim. 0079e638-2bb0-ee48-a15d-e560e3720622. Voidaan QGIS:ssä antaa automaattisesti attribuuttilomake-toiminnon avulla.       | kyllä
nolla_pvm                    | date              |  Päivämäärä, jonka jälkeistä muutoksen suuruutta kuvataan.      |
toteutunut_pvm               | date              |  Toteutumisen ajankohta      |
vaestomaara_muutos           | smallint          |  Väestömäärän muutos      |
tyopaikkamaara_muutos        | smallint          |  Työpaikkojen lkm muutos      |
kerrostalo_kem_muutos        | smallint          | Asuinkerrostalojen kokonaiskerrosalan muutos       |
rivitalo_kem_muutos          | smallint          | Rivitalojen kokonaiskerrosalan muutos       |
omakotitalo_kem_muutos       | smallint          | Omakotitalojen kokonaiskerrosalan muutos       |
muu_kem_muutos               | smallint          | Muuhun kuin asumiseen tarkoitetun kokonaiskerrosalan muutos       |
ehdol_kerrostalo_kem         | smallint          | Luku kuvaa sitä, kuinka monta kerrosneliötä asuinkerrostaloille osoitetusta kerrosalasta oli riippuvaista siitä, että olemassa olevassa rakennuskannassa tehdään huomattavia muutoksia.       |
ehdol_rivitalo_kem           | smallint          | Luku kuvaa sitä, kuinka monta kerrosneliötä rivitaloille osoitetusta kerrosalasta oli riippuvaista siitä, että olemassa olevassa rakennuskannassa tehdään huomattavia muutoksia.       |
ehdol_omakotitalo_kem        | smallint          | Luku kuvaa sitä, kuinka monta kerrosneliötä omakotitaloille osoitetusta kerrosalasta oli riippuvaista siitä, että olemassa olevassa rakennuskannassa tehdään huomattavia muutoksia.       |
ehdol_muu_kem                | smallint          | Luku kuvaa sitä, kuinka monta kerrosneliötä muuhun kuin asumiseen  osoitetusta kerrosalasta oli riippuvaista siitä, että olemassa olevassa rakennuskannassa tehdään huomattavia muutoksia.       |
ehdol_syyt                   | character varying | Lyhyt sanallinen kuvaus siitä, miksi ehdol_*_kem sarakkeen kerrosala oli ehdollista, eli oliko ko kerrosalan toteutumisen ehtona esimerkiksi olemassa olevan rakennuskannan purkaminen, rakennusten korottaminen, tms.       |
poist_kerrostalo_kem_muutos  | smallint          |  Yleiskaavan mukaisen asuinkerrostalojen varannon poistuma kerrosneliöinä      |
poist_rivitalo_kem_muutos    | smallint          |   Yleiskaavan mukaisen rivitalojen varannon poistuma kerrosneliöinä      |
poist_omakotitalo_kem_muutos | smallint          | Yleiskaavan mukaisen omakotitalojen varannon poistuma kerrosneliöinä        |
poist_muu_kem_muutos         | smallint          |  Yleiskaavan mukaisen muuhun kuin asumiseen tarkoitetun varannon poistuma kerrosneliöinä       |
poist_lisatiedot             | character varying | Lyhyt poistumiseen liittyvä selite       |
muut_lisatiedot              | character varying | Mahdolliset muut lisätiedot       |
