Tehtävät 1-4 perustuvat [viikon 5 kalvoihin](https://github.com/mluukkai/OTM2015/blob/master/luennot/luento5.pdf) 12-31 sekä aiempien viikkojen materiaaliin. Tehtävät 4 ja 5 perustuvat [viikon 4 kalvojen](https://github.com/mluukkai/OTM2015/blob/master/luennot/luento4.pdf) sivuihin 26-50 ja 55-60. 

MongoDB:n kyselyihin liittyvissä tehtävissä 6 ja 7 harjoitellaan itsenäistä tiedonhakua.

## 1 

Seuraavassa on lueteltu käsitteitä, jotka ovat jossain suhteessa keskenään. Mitä suhdetyyppiä (normaali yhteys, kompositio, perintä, riippuvuus, ...) kussakin tapauksessa kannattaa käyttää (vai onko kyse jostain ihan muusta?). Piirrä esim. pieni luokkakaavio jokaisesta tilanteesta.

* Ruokaileva filosofi käyttää haarukkaa
* Unixissa tiedosto on joko tavallinen tiedosto tai hakemisto
* Monikulmion kulmat ovat järjestetty jono pisteitä
* Opiskelija hallitsee Java-kielen 

## 2

Jatketaan ykköstehtävän tyylisillä nopeilla.

* Ihmisellä on syntymävuosi
* Hiiri, näppäimistö ja Näyttö ovat I/O-laitteita (eli tietokoneen syötelaite)
* Polku yhdistää kaksi kylää
* Monopolissa on 2-8 Pelaajaa. Pelaaja voi olla yksittäinen henkilö tai joukkue. Joukkue koostuu yksittäisistä henkilöistä

## 3.

Laajennetaan toissaviikolla aloitettua monopolin luokkamallia. Ota pohjaksi oma toissaviikkoinen ratkaisusi tai esimerkkivastaus.

Voit olettaa, että kyseessä on tietokonepelinä toteutettava monopoli.

Seuraavassa asioita, jotka pitäisi tulla mallissa esille.

Ruutuja on useampaa eri tyyppiä:
* aloitusruutu
* vankila
* sattuma ja yhteismaa
* asemat ja laitokset
* normaalit kadut (joihin liittyy nimi)

Monopolipelin täytyy tuntea sekä aloitusruudun että vankilan sijainti.

Jokaiseen ruutuun liittyy jokin toiminto. 

Sattuma- ja yhteismaaruutuihin liittyy kortteja, joihin kuhunkin liittyy joku toiminto. 

Toimintoja on useanlaisia. Ei ole vielä tarvetta tarkentaa toiminnon laatua.

Normaaleille kaduille voi rakentaa korkeintaan 4 taloa tai yhden hotellin. Kadun voi omistaa joku pelaajista. Pelaajilla on rahaa. 

Tässä vaiheessa ei vielä liitetä peliin metodeja. 

## 4 ja 5 (kahden rastin arvoinen tehtävä)

Ohjelmoinnin jatkokurssin kolmannen viikon päättää tehtävä [numerotiedustelu](http://www.cs.helsinki.fi/group/java/s15-materiaali/viikko10/#151numerotiedustelu). Hae koneellesi osoitteesta https://github.com/mluukkai/OTM2015/tree/master/koodi/ löytyvä tiedosto [Numerotiedustelu.zip](https://github.com/mluukkai/OTM2015/raw/master/koodi/Numerotiedustelu.zip) ja pura se koneellesi. Zip-pakkauksesta purkautuu NetBeans-projekti, joka sisältää numerotiedustelun koodirungon.

Täydennä koodi siten, että henkilön numero- ja osoitetiedot talletetaan MongoDB:hen, ja että  ohjelmalla on seuraava toiminnallisuus:
* puhelinnumeron lisäys henkilölle
* henkilön puhelinnumeroiden haku
* numeroa vastaavan henkilön nimen haku
* osoitteen lisäys henkilölle
* henkilön tietojen (osoite ja puhelinnumero) haku
* henkilön tietojen poisto

Ohjelman haluttua toiminnallisuutta on esitelty [tehtävämäärittelyssä](http://www.cs.helsinki.fi/group/java/s15-materiaali/viikko10/#151numerotiedustelu). **Huom:** emme nyt toteuta tehtävämäärittelyssä olevaa seitsemättä toimintoa.

Muutama lisäohje:
* saat mViewerin windowsilla auki tuplaklikkaamalla tiedostoa _start_mViewer_
* Macissa ja Linuxissa joudut käynnistämään ohjelman antamalla komentoriviltä eli **terminaalista**, mViewerin sisältämässä hakemistossa komento ./start_mViewer.sh
* mViewer on selaimen kautta käytettävä sovellus. Pääset sovellukseen menemällä osoitteeseen _http://localhost:8080_

Olioiden kantaan tallettamiseen ja kyselyihin liittyvä koodi kannattaa tehdä luokan <code>NumeroJaOsoitePalvelu</code> metodeihin. 



Ohjeita Mongon käyttöön [viikon 4 kalvojen](https://github.com/mluukkai/OTM2015/blob/master/luennot/luento4.pdf) sivuilta 26-60 ja [viikon 4 paikanpäälla tehdyistä tehtävistä] (https://github.com/mluukkai/OTM2015/wiki/Viikon-4-paikanpaalla-tehtavat). Luo tehtävää varten palvelimella _ohtu.jamo.fi_ sijaitsevaan mongoon uniikin nimen omaava tietokanta, esim. _lh_12345678_, missä 12345678 on opiskelijanumerosi. Ohjeet tietokannan luomiseen löytyvät viikon 4 paikanpäällä tehdyistä tehtävistä.


## 6

Olemme toistaiseksi tehneet kaikki MongoDB:hen kohdistuneet kyselyt Morphia-kirjaston avulla. Harjoitellaan nyt kyselyjen tekemistä suoraan käyttäen Mongon kyselykieltä. Tutustu ensin seuraavaan
[https://docs.mongodb.org/manual/tutorial/query-documents/](https://docs.mongodb.org/manual/tutorial/query-documents/)

Tarkastelun alla on kokoelma, johon on talletettu verkkokaupan myyntitapahtumia. Kokoelman dokumentit näyttävät seuraavilta:

```javascript
{
    "_id": {"$oid": "564f70662c2066f10b1fd531"},
    "ostokset": [
      {
        "tuote": {
          "nimi": "karhu",
          "valmistaja": "Koff",
          "tuoteryhma": "alkoholijuoma"
        },
        "lukumaara": 24,
        "yksikkohinta": 1.4
      },
      {
        "tuote": {
          "nimi": "kevytmaito",
          "valmistaja": "Valio",
          "tuoteryhma": "elintarvike"
        },
        "lukumaara": 3,
        "yksikkohinta": 1.3
      }
    ],
    "asiakas": {
      "nimi": {
        "etunimi": "Arto",
        "sukunimi": "Vihavainen"
      },
      "puhelinnumerot": [
        "040-123456"
      ],
      "email": "arto@cs.helsinki.fi",
      "asiakasnumero": 1234,
      "laskutusosoite": {
        "katu": "mannerheimintie 1",
        "postinumero": "00100",
        "kaupunki": "helsinki"
      },
      "toimitusosoite": {
        "katu": "mannerheimintie 1",
        "postinumero": "00100",
        "kaupunki": "helsinki"
      },
      "kanta_asiakas": true
    },
    "postimaksu": 8.5,
    "alennus": 5.0,
    "maksettu": true,
    "toimitettu": true
  } 
```

Dokumentti siis sisältää myyntitapahtuman asiakkaan tietojen lisäksi listan tapahtumaan sisältyneistä tuotteista ja niiden kappalemääristä. Dokumenttiin on talletettu myös myyntitapahtuman status (onko maksettu ja toimitettu).

Pääset tekemään kantaan kyselyjä osoitteessa [https://tktlmongo.herokuapp.com/db](https://tktlmongo.herokuapp.com/db) olevan yksinkertaisen sovelluksen avulla. **Huom:** joskus sivun avautumisessa kestää noin 10 sekuntia.

Esim. listan kaikista jo maksetuista myyntitapahtumista saat kirjoittamalla syötekenttään
```javascript
{
  "maksettu": true
}
```

**Huomaa**, että toisin kuin Mongon dokumentaation esimerkeissä, on kyselyissä _kaikki avaimet annettava hipsuissa_. Esim. kysely _ikä on suurempi kuin 17_ tehtäisiin seuraavasti:

```javascript
{
  "ika": { "$gt" : 17 } 
}
```

ja painamalla _query_

Tee kyselyt, jotka palauttavat myyntitapahtumat

* joihin liittyy vähintään 5 euron alennus
* jotka sisältävät tuotteita, joiden tuoteryhmä on _alkoholijuoma_
* jotka sisältävät jotain tuotetta vain yhden kappaleen 
* jotka sisältävät yli 20 kappaletta samaa tuotetta (voit olettaa että samat tuotteet ovat aina saman ostos-alidokumentin sisällä)
* jotka sisältävät vähintään yhden Koffin valmistaman tuotteen

**HUOM:** kyselyt tulee aina määritellä yksittäisinä JSON:eina eli {}-merkein ympäröitynä.

Haastava bonustehtävä (ei edellytetä laskarirastiin):
Tee kysely joka palauttavat myyntitapahtumat, jotka sisältävät vähintään yhden _Koffin valmistaman tuotteen alkoholitutteen_

## 7 

Normaalit mongo-kyselyt palauttavat kokoelmasta kaikki ne dokumentit, jotka toteuttavat kyselyehdon. Mongon _aggregaattikyselyt_ tarjoavat huomattavasti monipuolisemman tavan tiedon hakuun.

Aggregaattikyselyssä määritellään aina _joukko_ tai oikeastaan _jono_ operaatioita ([aggregation pipeline](https://docs.mongodb.org/v3.0/core/aggregation-pipeline/)), jotka suoritetaan peräkkäin kokoelman datalle. Viimeisen operaation tuloksena oleva data on koko operaation tulos.

Voisimme esim. saada listan kaikista asiakkaista, joilla on maksamaton ostos tekemällä seuraavan aggregaattikyselyn:

```javascript
[
 {
    "$match": {
      "maksettu": true
    }
 },
 { 
    "$project": { 
      "asiakas": 1
    } 
 }
]
```

Kyselyn ensimmäinen osa ($match) valitsee kokoelmasta maksamattomat myyntitapahtumat. Kyselyn toinen osa ($project).
poistaa jäljelle jääneistä dokumenteista muut avaimet paitsi avaimen _asiakas_.

Aloita lukemalla
[https://www.safaribooksonline.com/blog/2013/06/21/aggregation-in-mongodb/](https://www.safaribooksonline.com/blog/2013/06/21/aggregation-in-mongodb/)
ja 
[https://docs.mongodb.org/manual/core/aggregation-pipeline/](https://docs.mongodb.org/manual/core/aggregation-pipeline/)

Tehtäviä tehdessäsi eri operaatioita tarkemmin selittävä [https://docs.mongodb.org/manual/meta/aggregation-quick-reference/](https://docs.mongodb.org/manual/meta/aggregation-quick-reference/) on hyödyllinen.

**Huomaa, että** aggregaattikyselyt pitää aina määritellä JSON-taulukkona, eli []-merkein ympäröitynä listana yksittäisiä, pilkuin erotettuja JSON:eita. 

Tee seuraavat aggregaattikyselyt
* listaa kaikki asiakkaat, joille ei ole toimitettu jo maksettuja ostoksia (listaa siis pelkät asiakkaan tiedot)
* listaa Arto Vihavaisen ostamat tuotteet ja niiden lukumäärät (älä siis näytä myyntitapahtumista muuta kuin alidokumentti ostokset, älä myöskään näytä dokumenttien _id-kenttiä) 
* listaa Arto Vihavaisen ostamat tuotteet, mutta ei niiden lukumääriä
* muuta edellistä listausta _$unwind_-operaation avulla, siten että saman ostoksen alla on enää yksi tuote, ts. tulos näyttää seuraavalta:

```javascript
[
  {
    "ostokset": {
      "tuote": {
        "nimi": "karhu",
        "valmistaja": "Koff",
        "tuoteryhma": "alkoholijuoma"
      }
    }
  },
  {
    "ostokset": {
      "tuote": {
        "nimi": "kevytmaito",
        "valmistaja": "Valio",
        "tuoteryhma": "elintarvike"
      }
    }
  },
  {
    "ostokset": {
      "tuote": {
        "nimi": "Introduction to programming",
        "valmistaja": "Addison Wesley",
        "tuoteryhma": "kirja"
      }
    }
  },
  ...
]
```

*  Muuta edellisen tulosta _$project-operaation avulla siten, että avaimesta _ostokset_ päästään eroon:

```javascript
[
  {
    "tuote": {
      "nimi": "karhu",
      "valmistaja": "Koff",
      "tuoteryhma": "alkoholijuoma"
    }
  },
  {
    "tuote": {
      "nimi": "kevytmaito",
      "valmistaja": "Valio",
      "tuoteryhma": "elintarvike"
    }
  },
  ...
]
```

Tämä kohta on hieman vaikeampi. Mongon manuaalin kohta [https://docs.mongodb.org/manual/reference/operator/aggregation/project/#add-new-fields-or-reset-existing-fields](https://docs.mongodb.org/manual/reference/operator/aggregation/project/#add-new-fields-or-reset-existing-fields) tarjoaa epäsuoran vihjeen.