Koodilista asuntojen/rakennusten käyttötavoista, joille voidaan tehdä tarkempia mitoitus- ja varantolaskelmia. 

Sarake |    Tyyppi    | Kuvaus | Vaadittu
--------|--------------|--------|----------
id     | uuid         |  Uniikki ID tietokannassa, esim. 0079e638-2bb0-ee48-a15d-e560e3720622. Voidaan QGIS:ssä antaa automaattisesti attribuuttilomake-toiminnon avulla.      | kyllä
tyyppi | yk_mitoitus_varanto.kayttotapa_tyyppi | Vaihtoehtoisia arvoja voidaan luoda lisää, mutta 9.9.2018 mahdolliset arvot: 'ykkosasunto', 'kakkosasunto', 'tilapainen', 'kylmillaan'       |