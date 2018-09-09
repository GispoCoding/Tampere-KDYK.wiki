Tiettyyn yleiskaavaan liittyvä yleismääräys.

Sarake         |      Tyyppi       | Kuvaus | Vaadittu
-----------------------|-------------------|--------|----------
id                    | uuid              |   Uniikki ID tietokannassa, esim. 0079e638-2bb0-ee48-a15d-e560e3720622     | kyllä
nimi                  | character varying |   Voidaan käyttää, jos yleismääräys halutaan nimetä     | 
lyhenne               | character varying |   Voidaan käyttää, jos nimelle halutaan lyhenne     | 
maaraysteksti         | character varying |   Laillisesti sitova määräyksen teksti     | 
kuvaus                | character varying |   Voidaan käyttää, jos halutaan sisällyttää ei-laillisesti sitova kuvaus     | 
diaari_nro            | character varying |   Diaarinumero on yleiskaavan virallinen diaariointinumero. Yleiskaavalla voi olla yksi tai useampia diaarinumeroita. Ensimmäinen diaarinumero päivitetään tietokantaan viimeistään kaavan tullessa vireille, mahdolliset muut diaarinumerot sitä mukaa kun niitä kaavalle lisätään.     | 
voimaantulopvm        | date              |   Yleismääräyksen voimaantulopäivämäärä. [INSPIRE-direktiivin LegislationCitation-taulusta](http://inspire-regadmin.jrc.ec.europa.eu/dataspecification/ScopeObjectDetail.action;jsessionid=F013E34AFF74FB743F446441269864CD?objectDetailId=9615)     | 
kumoamispvm           | date              |   Yleismääräyksen kumoamispäivämäärä. [INSPIRE-direktiivin LegislationCitation-taulusta](http://inspire-regadmin.jrc.ec.europa.eu/dataspecification/ScopeObjectDetail.action;jsessionid=F013E34AFF74FB743F446441269864CD?objectDetailId=9615)    | 
taso                  | character varying |   [INSPIRE-direktiivin LegislationCitation-taulusta](http://inspire-regadmin.jrc.ec.europa.eu/dataspecification/ScopeObjectDetail.action;jsessionid=F013E34AFF74FB743F446441269864CD?objectDetailId=9615)     | 
viite                 | character varying |   [INSPIRE-direktiivin LegislationCitation-taulusta](http://inspire-regadmin.jrc.ec.europa.eu/dataspecification/ScopeObjectDetail.action;jsessionid=F013E34AFF74FB743F446441269864CD?objectDetailId=9615)     | 
paivays               | date              |  [INSPIRE-direktiivin LegislationCitation-taulusta](http://inspire-regadmin.jrc.ec.europa.eu/dataspecification/ScopeObjectDetail.action;jsessionid=F013E34AFF74FB743F446441269864CD?objectDetailId=9615)      | 
linkki                | character varying |  [INSPIRE-direktiivin LegislationCitation-taulusta](http://inspire-regadmin.jrc.ec.europa.eu/dataspecification/ScopeObjectDetail.action;jsessionid=F013E34AFF74FB743F446441269864CD?objectDetailId=9615)      | 
spesifinen_referenssi | character varying |   [INSPIRE-direktiivin LegislationCitation-taulusta](http://inspire-regadmin.jrc.ec.europa.eu/dataspecification/ScopeObjectDetail.action;jsessionid=F013E34AFF74FB743F446441269864CD?objectDetailId=9615)     | 
kaavamaarays_url      | character varying |   Voidaan käyttää, jos kaavamääräys löytyy jonkin URL-osoitteen kautta. Voi vastata saraketta linkki, mutta eri muodossa. Esimerkiksi: https://www.tampere.fi/asuminen-ja-ymparisto/kaavoitus/yleiskaavoitus/voimassa-olevat-yleiskaavat/kantakaupungin-yleiskaava-2040/kartta-1.html#yhdyskuntarakenne   | 
huomio                | character varying |  Voidaan käyttää, jos halutaan tallentaa huomio määräykseen liityen      | 
id_yleiskaava         | uuid              |   Vierasavain yk_yleiskaava.yleiskaava-tauluun, joka määrittelee yleiskaavan, johon tämä yleismääräys-taulun rivi liityy     | 
