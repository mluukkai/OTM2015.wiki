Olemme harjoitelleet kurssilla parin viikon ajan sovellusalueen käsitteistöä ja käsitteiden suhteita kuvaavan _määrittelyvaiheen luokkakaavion_ tekemistä. Määrittelyvaiheen luokkakaavio toimii inspiraationa ohjelmiston suunnittelulle, ja osa määrittelyvaiheen aikana identifioiduista luokista, esim. olutkaupan luokat Asiakas, Ostoskori, Ostos ja Tuote tulevat todennäköisesti löytymään myös ohjelmakoodista. Osa luokista on luonteeltaan sellaisia, että niiden olioiden tiedot on talletettava pysyvästi esim. tietokantaan. Olutkaupassa tälläisiä olisivat ainakin asiakas- ja tuote- oliot.

Tutustumme tänään [MongoDB:hen](https://www.mongodb.org/) ja erityisesti Java-olioiden tallentamiseen Mongoon [Morphia](http://mongodb.github.io/morphia/)-kirjaston avulla.

Tehtävät petustuvat [viikon 4 kalvojen](https://github.com/mluukkai/OTM2015/blob/master/luennot/luento4.pdf) sivuihin 26-50 ja 55-60

## 1. Mongo käyttöön

Kurssia varten on osoitteeseen http://ohtu.jamo.fi asennettu MongoDB. 

Käytämme tehtävästä 2 lähtien Mongoa Java-koodista käsin. Tietokantaa käyttävää sovellusta tehdessä on kuitenkin erittäin tärkeä ottaa yhteyttä tietokantaan suoraan ja tarkkailla, että kehitettävä ohjelma käyttää kantaa suunnittelemallamme tavalla (esim. dokumenttien lisäykset onnistuvat, kyselyt palauttavat oikeat dokumentit...).  

Voisimme ottaa tietokantaan yhteyden Mongo-konsolilla. Tietokannan käyttö konsolin kautta on kuitenkin hieman työlästä, joten muodostamme yhteyden grafisen administraatiotyökalun [mViewerin](https://github.com/Imaginea/mViewer) avulla.

Lataa mViewer.zip osoitteesta [https://github.com/mluukkai/OTM2015/tree/master/misc](https://github.com/mluukkai/OTM2015/tree/master/misc). Pura pakkaus ja käynnistä sovellus antamalla terminaalista, mViewerin sisältämässä komento _./start_mViewer.sh_ 

mViewer on selaimen kautta käytettävä sovellus. Pääset sovellukseen menemällä osoitteeseen _http://localhost:8080_

**Huom:** jos mViewer ei jostain syystä toimi koneellasi, voit käyttää hieman vanhanaikaisempaa, mutta kuitenkin riittävän hyvin toimivaa vaihtoehtoa UMongoa, joka löytyy [täältä](http://edgytech.com/umongo/). Jos käytät UMongoa, huomaa seuraavat:
* yhteys tietokantaan muodostetaan valitsemalla _file->connect_ ja kynäsymbolia klikkaamalla määrittelemällä palvelimeksi_ ohtu.jamo.fi_
* kokoelman sisällön näkee tekemällä kokoelmalle _find_ tyhjällä hakuehdolla

Määrittele kohtaan _host_ osoitteeksi _ohtu.jamo.fi_ ja klikkaa _go_

Luo itsellesi tietokanta klikkaamalla _new_. Keksi tietokannalle joku uniikki nimi, esim. _otm_12345678_ missä 12345678 on opiskelijanumerosi.

Luo tietokantaasi uusi _kokoelma_:

![](https://github.com/mluukkai/OTM2015/blob/master/kuvat/mongo1.png)

anna kokoelmalle nimeksi esim. _test_

Lisää kokoelmaan (jonka pitäisi näkyä kohdassa _collections_) dokumentti

```javascript
{
  "opiskelija": "Arto",
  "kurssi": "ohpe",
  "arvosana": 4
}
```

Muuta dokumenttia siten, että arvosanaksi tulee 5. 

Lisää noin 5 opintosuoritusta kuvaavaa dokumenttia, osa Artolle ja osa jollekin muulle henkilölle. Tee osa opintosuorituksista muillekin kursseille kuin ohtu.

Tee seuraava kysely ja katso mitä dokumentteja se palauttaa (kysely kirjoitetaan kohtaan _query executor_):

```javascript
{ 
  "opiskelija": "Arto" 
}
```

Tee kysely, joka palauttaa kaikki kurssin _ohpe_ suoritukset.

Poista muutama dokumentti kokoelmasta.

Poista koko kokoelma.

Vaikka siirrymme nyt käsittelemään tietokantaa Java-koodista käsin, pidä kuitenkin web-konsoli koko ajan auki!

## 2. Mongo ja Java: oliot kantaan

Hae koneellesi osoitteesta [https://github.com/mluukkai/OTM2015/tree/master/koodi/](https://github.com/mluukkai/OTM2015/tree/master/koodi/) löytyvä tiedosto [Ilmo.zip](https://github.com/mluukkai/OTM2015/raw/master/koodi/Ilmo.zip) ja pura se koneellesi. Zip-pakkauksesta purkautuu NetBeans-projekti.

Projektissa on valmiina muutama luokka. Ohjelman sovelluslogiikka on kirjoitettu luokan <code>Ilmo</code> sisälle. Pääohjelma <code>Main</main> ainoastaan luo sovelluslogiikaolion ja aloittaa sen suorituksen:

```java
public class Main {
    public static void main(String[] args) {
        Ilmo sovellus = new Ilmo();
        sovellus.suorita();
    }
}
```

Mielenkiintoisempia ovat luokat <code>Ilmo</code>, <code>Opiskelija</code> ja <code>Ilmoittautuminen</code>.

Luokka <code>Opiskelija</code> on määritelty mongoon talletettavaksi luokaksi. Opiskelijan tallentamat dokumentit _sisällyttävät_ itseensä listan ilmoittautumisia:

```java
@Entity
public class Opiskelija {
    @Id
    private ObjectId id; 
    
    private String nimi;
    private String paaAine;
    @Embedded
    private List<Ilmoittautuminen> ilmoittautumiset;
}
```

Ilmoittautuminen on suoraviivainen. Huomaa, että luokkaa _ei ole merkitty_ tietokantaan talletettavaksi:

```java
public class Ilmoittautuminen {
    private String kurssi;
    private int ryhma;
```

Sovelluslogiikasta vastaava luokka <code>Ilmo</code> näyttää seuraavalta:

```java
public class Ilmo {
    private Datastore store;
    private Scanner lukija;

    public Ilmo() {
        lukija = new Scanner(System.in);
        Morphia morphia = new Morphia();
        MongoClient mc = new MongoClient("80.69.172.211:27017");
        store = morphia.createDatastore(mc, "TIETOKANTASI_NIMI_TÄHÄN");        
    }

    public void suorita() {
        // sovelluksen koodi tänne
        Opiskelija o = new Opiskelija("Petri", "TKTL");
        o.ilmoittaudu("tikape", 2);
        o.ilmoittaudu("tilpe", 1);
        o.ilmoittaudu("lama", 3);
        System.out.println(o);   
    }
```

Konstruktori luo <code>Datastorage</code>-tyyppisen olion <code>store</code>, jonka avulla suoritetaan kaikki tietokantaoperaatiot. 

**Huomaa**, että joudut määrittelemään koodiin oman tietokantasi nimen (joka siis on muotoa otm<numero>).

Laajenna ohjelmaa siten, että metodissa _suorita_ luotu olio **talletetaan kantaan**. Tarkista selaimen (eli mViewerin tietokantanäkymän) avulla, että olio tallentuu kantaan.

Muista, että voit poistaa dokumentteja tai kokonaisia kokoelmia kannasta jos luot kantaan vahingossa vääränlaisia dokumentteja.

Kun olet varmistunut, että olio tallentui kantaan, **luo uusi opiskelija** vaihtamalla luotavan olion tietoja (opiskelijan nimi ja kurssit sekä ryhmät joille ilmoittaudutaan), suorita ohjelma ja varmista selaimen avulla, että tallennus onnistui.

**Poista tai kommentoi** oliot tallettava koodi.

## 3. Olioita kannasta

Muuta metodi _suorita_ sellaiseksi, että se **hakee kaikki opiskelijat kannasta ja tulostaa ne**

```java
    public void suorita() {
        List<Opiskelija> opiskelijat = kysely joka hakee kaikki opiskelijat kannasta
        for (Opiskelija opiskelija : opiskelijat) {
            System.out.println(opiskelija);
        }
    }
```

Tee koodiisi if-rakenne ja laita edellisen kohdan koodi sellaiseen if:in haaraan mihin ei koskaan mennä ja tee koodi, joka **tulostaa käyttäjän pyytämän opiskelijan ilmoittautumiset**:

```java
    public void suorita() {
        int valinta = 2;
        if (valinta==1) {
          // edellisen kohdan koodi
        } else if (valinta==2)   
          String kuka = lukija.nextLine()
          Opiskelija opiskelija = kysely joka hakee opiskelijan, jolla käyttäjän syöttämä nimi
          System.out.println(opiskelija);
        }
    }
```

Tee if:iin kolmas haara joka **tulostaa ne opiskelijat, joiden pääaine on käyttäjän syöttämä**:

```java
    public void suorita() {
        int valinta = 3;
        if (valinta==1) {
          // ensimmäisen kohdan koodi
        } else if (valinta==2) { 
          // edellisen kohdan koodi
        } else if (valinta==3) {
          String paaAine = lukija.nextLine();
          // kysely joka hakee ne opiskelijat joiden pääaine on käyttäjän syöttämä
        }
    }
```

## 4. Muutokset olioihin

Tee metodiin _suorita_ koodi (esim. edellisten tapaan if:in haaraksi), joka hakee tietokannasta Petrin ja **lisää uuden ilmoittautumisen** (kurssi idm, ryhmä 1) sekä **muuttaa** kurssin _lama_ ryhmän numeroksi 4. 

Tee lopuksi koodi, joka **poistaa** Petriltä kurssin _tikape_ ilmottautumisen.

**Huomaa, että kaikkien tässä tehtävien muutosten on vaikutettava myös tietokantaan**

## 5. Haku sisällytettyjen olioiden perusteella

Lisää tietokantaan opiskelijoita suorittamalla luokassa Ilmo valmiina oleva metodi <code>alustaKanta</code>.

Kokeile metodin suorituksen jälkeen miltä kaikkien opiskelijoiden tulostus näyttää.

Toteuta metodiin _suorita_ omiksi if-haaroiksi toiminnallisuudet, jotka **tulostavat seuraavien kyselyjen paluttavien opiskelijoiden nimet**:
* opiskelijat, jotka ovat ilmoittautuneet käyttäjän syötteenä antamalle kurssille
* TKTL:n opiskelijat, jotka ovat ilmoittautuneet kurssille _otm_
* jonkun muun kuin TKTL:n opiskelijat, jotka ovat ilmoittautuneet yhdelle tai useammalle kursseista _otm_, _ohja_, _jtkt_


## 6. Osakunta

Projektissa on valmiina myös luokka <code>Osakunta</code>. 

* Muuta luokka sellaiseksi, että sen oliota voidaan tallettaa kantaan. Osakunnan jäsenenä olevat opiskelijat tulee tallettaa viitteinä osakunnan tallentavaan dokumenttiin. 

* Tee koodi, joka luo _Savolaisen osakunnan_ ja _Hämäläisosakunnan_ (tarkista niiden perustamisvuosi Wikipediasta) ja lisää kannassa olevat opiskelijat satunnaisesti toisen osakunnan jäseniksi. 

* Tee vielä lopuksi koodi, joka tulostaa osakunnat sekä niiden jäsenien nimet.

Huomaa, että [osakunnat](http://osakunta.fi/osakunnat) ovat siinä mielessä poikkeavia opiskelijajärjestöjä, että opiskelija voi olla ainoastaan yhden osakunnan jäsenenä. Osakuntien ja opiskelijoiden välillä on siis _yhden suhde moneen_ -yhteys.