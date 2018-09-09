Taulun tietojen avulla voidaan tarkemmin tilastoida tapahtuneita väestörarakenteen muutoksia tietyssä ikäryhmässä ja/tai erityisryhmässä.

Sarake      |      Tyyppi       | Kuvaus | Vaadittu
-----------------|-------------------|--------|----------
id              | uuid              |  Uniikki ID tietokannassa, esim. 0079e638-2bb0-ee48-a15d-e560e3720622. Voidaan QGIS:ssä antaa automaattisesti attribuuttilomake-toiminnon avulla.      | kyllä
pvm             | date              |  Ajankohta, jota tähän riville tallenettu toteutuma koskee      |
alku_ikavuosi   | smallint          |  Ikäryhmän nuorin ikä, esim. 15-64 vuotiaille tämä on 15      |
loppu_ikavuosi  | smallint          |  Ikäryhmän vanhin ikä, esim. 15-64 vuotiaille tämä on 64      |
lukumaara       | smallint          |   Väestön lkm ikäryhmässä ja/tai erityisryhmässä     |
lisatiedot      | character varying | 	Mahdolliset lisätiedot       |
id_erityisryhma | uuid              |   Vierasavain yk_mitoitus_varanto.erityisryhma-taulun riviin, jos toteutuma koskee tiettyä erityisryhmää. Voidaan QGIS:ssä antaa lista vaihtoehdoista attribuuttilomake-toiminnon avulla.     |
