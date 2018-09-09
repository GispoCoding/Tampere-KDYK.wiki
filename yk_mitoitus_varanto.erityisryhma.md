Koodilista erityisryhmistä, joille voidaan tehdä tarkempia väestörakenteen mitoitus- ja varantolaskelmia. Osa erityisryhmistä on määritelty [aravalain (17.12.1993/1189) 13 §:ssä](https://www.finlex.fi/fi/laki/ajantasa/1993/19931189#L3P13). 

Sarake |    Tyyppi    | Kuvaus | Vaadittu
--------|--------------|--------|----------
id     | uuid         |  Uniikki ID tietokannassa, esim. 0079e638-2bb0-ee48-a15d-e560e3720622. Voidaan QGIS:ssä antaa automaattisesti attribuuttilomake-toiminnon avulla.      | kyllä
tyyppi | yk_mitoitus_varanto.erityisryhma_tyyppi | Vaihtoehtoisia arvoja voidaan luoda lisää, mutta 9.9.2018 mahdolliset arvot: 'tyoton', 'asunnoton', 'maahanmuuttaja', 'pakolainen', 'romani', 'kuulorajoitteinen', 'nakorajoitteinen', 'liikuntarajoitteinen', 'vammainen', 'vanhus'       |