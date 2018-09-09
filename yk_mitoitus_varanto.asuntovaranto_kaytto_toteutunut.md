Taulun tietojen avulla voidaan tarkemmin tilastoida tapahtuneita asuntovarannon muutoksia tietyn käyttötavan mukaan.

Sarake     |      Tyyppi       | Kuvaus | Vaadittu
---------------|-------------------|--------|----------
id            | uuid              | Uniikki ID tietokannassa, esim. 0079e638-2bb0-ee48-a15d-e560e3720622. Voidaan QGIS:ssä antaa automaattisesti attribuuttilomake-toiminnon avulla.       | kyllä
pvm           | date              |  Ajankohta, jota tähän riville tallenettu toteutuma koskee      |
kem_maara     | smallint          |  Kerrosneliöiden määrä käyttötavan mukaan      |
lisatiedot    | character varying |  Mahdolliset lisätiedot      |
id_kayttotapa | uuid              |   Vierasavain yk_mitoitus_varanto.kayttotapa-taulun riviin. Voidaan QGIS:ssä antaa lista vaihtoehdoista attribuuttilomake-toiminnon avulla     |
