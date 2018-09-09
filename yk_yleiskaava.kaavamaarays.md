Jokaista kaavamääräystä vastaa yksi rivi yk_yleiskaava.kaavamaarays-taulussa.

Sarake |       Typpi | Kuvaus | Vaadittu
-----------------------|-------------------|-----------|----------
id                    | uuid              | Uniikki ID tietokannassa, esim. 0079e638-2bb0-ee48-a15d-e560e3720622          | Kyllä |
nimi                  | character varying | Voidaan käyttää, jos halutaan antaa kaavamääräykselle nimi.          |          |
lyhenne               | character varying | Voidaan käyttää, jos halutaan antaa kaavamääräyksen nimelle lyhenne.          |          |
maaraysteksti         | character varying | Kaavamääräyksen laillisesti sitova teksti.          |          |
kuvaus                | character varying | Voidaan käyttää, jos halutaan antaa ei-laillisesti sitova kuvaus          |          |
diaari_nro            | character varying | Diaarinumero annetaan suunnitteluprosessiin liittyvässä kokouksessa          |          |
voimaantulopvm        | date              | Kaavamääräyksen voimaantulopäivämäärä. [INSPIRE-direktiivin LegislationCitation-taulusta](http://inspire-regadmin.jrc.ec.europa.eu/dataspecification/ScopeObjectDetail.action;jsessionid=F013E34AFF74FB743F446441269864CD?objectDetailId=9615)          |          |
kumoamispvm           | date              | Kaavamääräyksen kumoamispäivämäärä. [INSPIRE-direktiivin LegislationCitation-taulusta](http://inspire-regadmin.jrc.ec.europa.eu/dataspecification/ScopeObjectDetail.action;jsessionid=F013E34AFF74FB743F446441269864CD?objectDetailId=9615)          |          |
taso                  | character varying | [INSPIRE-direktiivin LegislationCitation-taulusta](http://inspire-regadmin.jrc.ec.europa.eu/dataspecification/ScopeObjectDetail.action;jsessionid=F013E34AFF74FB743F446441269864CD?objectDetailId=9615)         |          |
viite                 | character varying |  [INSPIRE-direktiivin LegislationCitation-taulusta](http://inspire-regadmin.jrc.ec.europa.eu/dataspecification/ScopeObjectDetail.action;jsessionid=F013E34AFF74FB743F446441269864CD?objectDetailId=9615)          |          |
paivays               | date              | [INSPIRE-direktiivin LegislationCitation-taulusta](http://inspire-regadmin.jrc.ec.europa.eu/dataspecification/ScopeObjectDetail.action;jsessionid=F013E34AFF74FB743F446441269864CD?objectDetailId=9615)         |          |
linkki                | character varying | [INSPIRE-direktiivin LegislationCitation-taulusta](http://inspire-regadmin.jrc.ec.europa.eu/dataspecification/ScopeObjectDetail.action;jsessionid=F013E34AFF74FB743F446441269864CD?objectDetailId=9615)          |          |
spesifinen_referenssi | character varying | [INSPIRE-direktiivin LegislationCitation-taulusta](http://inspire-regadmin.jrc.ec.europa.eu/dataspecification/ScopeObjectDetail.action;jsessionid=F013E34AFF74FB743F446441269864CD?objectDetailId=9615)          |          |
kaavamaarays_url      | character varying | Voidaan käyttää, jos kaavamääräys löytyy jonkin URL-osoitteen kautta. Voi vastata saraketta linkki, mutta eri muodossa. Esimerkiksi: https://www.tampere.fi/asuminen-ja-ymparisto/kaavoitus/yleiskaavoitus/voimassa-olevat-yleiskaavat/kantakaupungin-yleiskaava-2040/kartta-1.html#ohjeellinenkeskuspuistoverkostonkehittamistarve-alue          |          |
huomio                | character varying | Voidaan käyttää, jos halutaan tallentaa huomio määräykseen liityen          |          |
