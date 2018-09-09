Tampereen yleiskaava on julkaistu teemojen mukaisina karttoina. Esimerkiksi [Tampereen Kantakaupungin yleiskaava 2040](https://www.tampere.fi/asuminen-ja-ymparisto/kaavoitus/yleiskaavoitus/voimassa-olevat-yleiskaavat/kantakaupungin-yleiskaava-2040.html) sisältää neljä teemakarttaa: [Kartta 1: Yhdyskuntarakenne](https://www.tampere.fi/asuminen-ja-ymparisto/kaavoitus/yleiskaavoitus/voimassa-olevat-yleiskaavat/kantakaupungin-yleiskaava-2040/kartta-1.html), [Kartta 2: Viherympäristö ja vapaa-ajanpalvelut](https://www.tampere.fi/asuminen-ja-ymparisto/kaavoitus/yleiskaavoitus/voimassa-olevat-yleiskaavat/kantakaupungin-yleiskaava-2040/kartta-2.html), [Kartta 3: Kulttuuriperintö](https://www.tampere.fi/asuminen-ja-ymparisto/kaavoitus/yleiskaavoitus/voimassa-olevat-yleiskaavat/kantakaupungin-yleiskaava-2040/kartta-3.html) ja [Kartta 4: Kestävä vesitalous, ympäristöterveys ja yhdyskuntatekninen huolto](https://www.tampere.fi/asuminen-ja-ymparisto/kaavoitus/yleiskaavoitus/voimassa-olevat-yleiskaavat/kantakaupungin-yleiskaava-2040/kartta-4.html).

Sarake     |      Tyyppi       | Kuvaus | Vaadittu
---------------|-------------------|--------|----------
id            | uuid              |   Uniikki ID tietokannassa, esim. 0079e638-2bb0-ee48-a15d-e560e3720622     | kyllä
nimi          | character varying |  Teeman nimi, esim.  "Kartta 3: Kulttuuriperintö"     |
kuvaus        | character varying |  Teeman kuvaus      |
sld_url       | character varying |  Teemaan liittyvän SLD-tyylitiedoston sijaintiu-URL      |
id_yleiskaava | uuid              |  Vierasavain yk_yleiskaava.yleiskaava-tauluun, joka määrittelee yleiskaavan, johon tämä yleismääräys-taulun rivi liityy      |

