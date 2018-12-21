# Avoimen yleiskaavan tietomallin skeemojen, taulujen ja taulun kenttien kuvaukset

Tervetuloa! 

Alla olevat skeema-kuvaukset on tuotettu Sanna Jokelan, Gispo Oy, toimesta. Avoimen yleiskaavan tietomallin taulujen ja kenttien kuvaukset löytyvät sivussa olevien linkkien kautta. Tietokannan taulujen ja kenttien kuvaukset on tuottanut Erno Mäkinen, Gispo Oy. Kuvauksien tuottamiseen syötteitä on saatu Tampereen kaupungin työntekijöiden kanssa tehdystä yhteistyöstä.

Welcome! Please, see the table of contents on the further descriptions of the planned land use database model tables (in Finnish).

## Tietomallin skeemat

### yk_yleiskaava

Ydinskeema yk_yleiskaava sisältää esimerkiksi yleiskaava- ja kaavaobjekti_- sekä kaavamaarays -taulut. On luotu myös [2018-12-13-sqlviews.sql-skripti](https://github.com/GispoCoding/Tampere-KDYK/blob/master/database_model/2018-12-13-sqlviews.sql), jolla saadaan luotua erilaisia näkymiä, jotka tallentaan tämän skeeman alle vaikka ne eivät näykään tietomallikaavioissa. Kaavakohteet on jaettu pisteisiin, viivoihin ja alueisiin. Aluetaulu sisältää siis aluevaraukset sekä erilaiset osa-aluemerkinnät. Skeeman taulujen muotoiluun on vaikuttanut  kaavoitustyön tarpeet,  INSPIRE-vaatimukset ja Tampereen olemassa oleva kaava-aineisto.

### yk_metatiedot

Skeema yk_metatiedot sisältää kaavaan liittyviä metatietoja, joita esimerkiksi voidaan hyödyntää kaavan julkaisussa erilaisissa palveluissa.

### yk_prosessi 

Skeema yk_prosessi sisältää muun muassa tauluja lähtöaineistojen yhdistämiseksi kaavaan ja kaavaobjekteihin. Tietomallissa on pyritty joustavuuteen, jotta kaavoitustyötä voidaan tehdä tietomallin avulla mahdollisimman vähin rajoituksin. Esimerkiksi kaavoittaja voi yhdistää lähtöaineistoja haluaamiinsa kaavaobjekteihin, mutta se ei ole pakollista. Jotta lähtötietojen kohdekohtainen linkitys onnistuu, vaatii se lähtötiedoilta vähintään yksilöivän id:n eli UUID:n. Tämä on myös INSPIRE-direktiivin vaatimus kansallisille paikkatietovarannoille. Linkitys tapahtuu esimerkiksi lahtoaineisto -taulun avulla. Yhteys kaavakohteisiin luodaan lahtoaineisto_yleiskaava_yhteys -aputaulun avulla.

### yk_kuvaustekniikka ja yk_geoserver

Skeemat yk_kuvaustekniikka ja yk_geoserver helpottavat visualisointien luontia; jälkimmäinen skeema sisältää näkymiä, jotka mahdollistavat yleiskaavan sisällön visualisoinnin erikseen määritellyin teemoin. Teema-taulun arvojen avulla voidaan luokitella kaavakohteet teemakartaksi. Näin saadaan määriteltyä tietyt kohteet kuulumaan samaan teemaan ja sen perusteella voidaan muodostaa esimerkiksi teemakartta “[Tampereen Kantakaupungin yleiskaava 2040:n kartta 2 - viherympäristö ja vapaa-ajan palvelut](https://www.tampere.fi/tiedostot/y/ZG3dUYToh/Yk2040_Kartta2_Ehdotus_12_4_2017.pdf)”. Skeeman yk_geoserver näkymät luotiin tuottamalla testiaineistojen ja kohteisiin liittyvien teemojen avulla erilaisia näkymiä kaavatietoihin.  Näkymien avulla voidaan koostaa tietomallista eri tarpeisiin valmiita tietokokonaisuuksia ja hyödyntää niitä esimerkiksi QGIS:llä ja GeoServerillä.  Samalla mallilla voidaan tuottaa myös uusia näkymiä tietoihin.

### yk_suunnitteluparametrit

Skeema yk_suunnitteluparametrit sisältää tauluja, joiden avulla yleiskaavan suunnittelutyötä voidaan helpottaa. Tällaisia ovat mm. kohteisiin mahdollisesti liittyvä mittakaava tai jokin tavoiteaika kaavakohteen fyysiselle toteutukselle. Sovellus, jonka kautta tietomallin mukaista tietokanta-aineistoa käytetään jatkossa, voi hyödyntää yk_suunnitteluparametrien sisältämiä tauluja. Käytännössä suunnitteluparametrien hyödyntäminen onnistuisi esimerkiksi QGIS-ohjelmistossa parhaiten lisäosan toteutuksella.

### yk_mitoitus_varanto

Skeeman yk_mitoitus_varanto taulut on rakennettu niin että tietomalli toimisi varantotiedon runkona ja josta tietoa linkitettäisiin eteenpäin ainakin olemassa olevaan seurantajärjestelmään sekä mahdollisesti Tampereella Oracle tietokannassa olevaan Vasara-varantotauluun.

### yk_koodiluettelot ja yk_inspire

Kaavoitustyössä on käytössä erilaisia kaavan vaiheen ja kaavaobjektien käyttötarkoituksen koodistoja ja nämä koodiluettelot ovat mukana yk_koodiluettelot- ja yk_inspire-skeemojen kautta. Osa nyt käytössä olevista koodiluetteloista tulee täydentymään Ympäristöministeriön ohjeistuksen myötä.
