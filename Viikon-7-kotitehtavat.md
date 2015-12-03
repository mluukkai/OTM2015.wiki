## 1

Asiakaspalaverin aikana järjestelmää tilaava asiakas kertoi seuraavaa:

Yrityksellämme on joukko ruokien ja tuotteiden asetteluun erikoistuneita työntekijöitä, joiden toimenkuvana on kerätä ideoita ja kuvia ketjumme kahviloiden ja kauppojen asetteluista.  Tällä hetkellä käytämme sähköpostia digikameralla otettujen kuvien siirtämiseen, mutta haluaisimme jotain nykyaikaisempaa. 

Tavoitteenamme on saada teiltä järjestelmä, johon työntekijämme voivat lisätä työpäivien aikana kerättyjä kuvia.  Varustamme työntekijämme iPhone 6s -älypuhelimilla. Järjestelmän tulee tukea kännykälle asennetusta applikaatiosta lähetettyjen kuvien vastaanottamista. 

Jokaisella työntekijällä on käyttäjätunnus järjestelmään, jota käytetään myös tietona lähetetyissä kuvissa. Kuvia katsottaessa pitää siis näkyä kenen lähettämä kuva on. 

Järjestelmän pitää tarjota mahdollisuus kuvien listaamiseen eri kategorioihin, esimerkiksi sesonkeihin perustuen. Sesonkikategoriaan kuuluvat muunmuassa joulukuvat, pääsiäiskuvat jne.  Jokainen kuva voi olla yhdessä tai useammassa kategoriassa. Kuvia pitää myös pystyä hakemaan kategorioiden perusteella.

Käyttäjät voivat myös kommentoida toisten lisäämiä kuvia, sekä antaa niille suosituksia __like__-tyylisesti.  Normaalien työntekijöiden lisäksi järjestelmää käyttävät myös ns. managerit, jotka eivät itse lähetä kuvia järjestelmään, mutta voivat kommentoida niitä.  Managereiden pitää myös pystyä luomaan raportteja lähetetyistä kuvista. Kerran viikossa sihteerit siirtävät viikon aikana valmistuneet raportit järjestelmästä erilliseen toiminnanohjausjärjestelmäämme. 

*Tee ylläolevasta ohjelmakuvauksesta käyttötapausmalli*. Eli etsi käyttäjät (kertaa viikon 1 kalvoilta mikä on käyttötapauksen käyttäjä eli englanniksi actor), listaa käyttötapaukaukset (tarkkaa kuvausta ei tarvita, nimi, käyttäjät sekä esiehdot riittävät) ja piirrä käyttötapausdiagrammi.

## 2

Tee ylläolevasta kuvauksesta määrittelyvaiheen luokkakaavio, joka tarkentaa kuvienhallintajärjestelmän käsitteistön ja käsitteiden suhteet. 

HUOM: *älä lisää toiminnallisuutta määrittelyvaiheen luokkakaavioon*, älä mieti kuka tekee ja mitä, keskity luokkien olioiden pysyväkuontoisiin yhteyksiin. 

## 3

Ohjelmoinnin jatkokurssin kolmannen viikon tehtävä [Numerotiedustelu](http://www.cs.helsinki.fi/group/java/s15-materiaali/viikko10/#151numerotiedustelu) on tullu tutuksi tämänkin kurssin laskareista. Numerotiedustelulla on 7 eri toimintoa, joita käyttäjä käyttää "komentotulkin" tapaan. Perinteiden tapa toteuttaa komentotulkki on tehdä iso valintarakenne, jossa on oma if- (tai schwitch case -) haara  jokaista komentoa kohti. Rakenne on hieman ikävä ja laajennettavuudeltaan huono, sillä uuden komennon lisääminen edellyttää valintarakenteen todennäköisesti muutosten tekemistä useampaan paikkaan koodia.

Vaihtoehtoinen "olio-orientoitunut" tapa tehdä komentotulkki on tehdä jokaisesta esillisestä komennosta abstraktin luokan <code>Komento</code> aliluokkia. 

[https://github.com/mluukkai/OTM2015/tree/master/koodi/](https://github.com/mluukkai/OTM2015/tree/master/koodi/) löytyvä tiedosto [NumerotiedusteluVko7.zip](https://github.com/mluukkai/OTM2015/tree/master/koodi/NumerotiedusteluVko7.zip)

[Täältä](https://github.com/mluukkai/OTM2013/blob/master/koodi/Numerotiedustelu.zip?raw=true) löydät numerotiedustelusta version, jossa komentotulkki on toteutettu olio-orientoituneesti.

Kokeile ohjelmaa ja selvitä itsellesi sen toimintaperiaate. Ohjelman rakennetta ja toimintaperiaatetta ei välttämättä ole aluksi ihan helppo ymmärtää.

**Kuvaa ohjelman rakenne pakkauskaaviona.** Tässä tehtävässä ei ole tarvetta kuvata pakkauskaavion tasolla pakkausten sisällä olevia luokkia.

## 4

Kuvaa edellisen tehtävän ohjelman rakenne luokkakaaviona.

Huom: oliolla olevan HashMap:in voi ajatella luokkakaavion suhteen olevan samanlainen kuin ArrayList, eli sitä ei kannattane luokkakaavioon merkitä omana luokkanaan. 

Kaikkia Komennon periviä luokkia ei kaavioon kannata merkitä.

## 5

Kuvaa sekvenssikaaviona mitä tapahtuu kun edellisen tehtävän pääohjelma käynnistää sovelluksen eli kutsuu metodia <code>suorita</code> ja käyttäjä antaa komentoriville seuraavat syötteet:

<pre>
1
pekka
040-1234567
5
pekka
x
</pre>

Oliolla olevan HashMap:in voi ajatella myös sekvenssikaavion suhteen olevan samanlainen kuin ArrayList, eli sitä ei kannattane merkitä kaavioon omana oliona.

Aloita sekvenssikaavio siis hetkestä jolloin kaikki komento-oliot on jo luotu ja pääohjelma kutsuu luokan <code>Sovellus</code> metodia <code>suorita()</code>.

## 6 

Työpaikallasi kehitetään blogien julkaisemiseen tarkoitettu sovellusta. Alustavan suunnitelman mukaan sovellus sisältää seuraavat luokat:

```java
public class Blogi {
   String otsikko;
   String teksti;
   Henkilo kirjoittaja;
   List<Kommentti> kommentit;   
}

public class Henkilo {
   String nimi;
   String email;
   Osoite osoite;   
   List<Blogi> blogi;   
}

public class Osoite {
   String katu;
   String kaupunki;
   String maa;
}

public class Kommentti {
   String sisalto;
   Date paivamaara;   
}
```

Työnantajasi pyytää sinua miettimään, miten luokat kannattaisi tallettaa MongoDB:hen. 
* minkälaisia kokoelmia käyttäisit ratkaisussasi, ja minkälaisista avain-arvo-pareista kokoelmien dokumentit koostuisivat?
  * piirrä esimerkki tietokannan sisältöstä tilanteesta, jossa on olemassa 2 henkilöä, joista toisella on 1 blogi ja toisella 2. Kahteen blogeista on tehty muutama kommentti.
* miten koodi tulisi annotoida, jotta oliot tallentuisivat haluamallasi tavalla


## 7

Hae koneellesi osoitteesta [https://github.com/mluukkai/OTM2015/tree/master/koodi/](https://github.com/mluukkai/OTM2015/tree/master/koodi/) löytyvä tiedosto [Sateliittiseuranta.zip](https://github.com/mluukkai/OTM2015/tree/master/koodi/Sateliittiseuranta.zip) ja pura se koneellesi. Zip-pakkauksesta löytyy NetBeans-projekti, joka sisältää [lintujen sateliittiseurannan](https://www.luomus.fi/fi/satelliittiseurannat) hallinnointiin tarkoitetun sovelluksen.

Tutustu sovelluksen toimintaan.

Huomaat että koodi ei ole ihan priimaa.

Listaa koodista kaikki oliosuunnittelun periaatteita rikkovat kohdat ja koodihajut.

Refaktoroi koodi mahdollisimman siistiksi. Koodin toiminnallisuuden ei tule muuttua, eli pidä huoli siitä että et riko testejä!

## 8

*Anna kurssipalautetta* osoitteessa [http://ilmo.cs.helsinki.fi/kurssit/servlet/Valinta](http://ilmo.cs.helsinki.fi/kurssit/servlet/Valinta)

Haluamme paljon palautetta: mikä toimi, mikä ei, mitä käsiteltiin liikaa mitä liian vähän, jne.