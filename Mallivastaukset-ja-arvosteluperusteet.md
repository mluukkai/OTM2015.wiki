## 1 (Olli-Pekka)

### a) Termit

#### Yksikkötestaus
Tutkitaan yksittäisten metodien ja luokkien toimintaa. Javassa yksikkötestaamiseen käytetään JUnit ohjelmistokehystä.

#### Integraatiotestaus
Tutkitaan komponenttien välistä yhteentoimivuutta. Erityisesti suunnitteluvaiheessa erillisten komponenttien välille määritetyt rajapinnat.

#### Järjestelmätestaus
Toiselta nimeltään *hyväksymistestaus*, joka testaa sovelluskokonaisuutta ja vertaa, että se toimii vaatimusdokumentin mukaisesti.

#### Regressiotestaus
Järjestelmän muutoksien jälkeen ajettavat testit, jotka varmisavat, että muutokset eivät riko mitään ehjää. Koostuvat usein kaikista edellämainituista testaustyypeistä.

**0,75 pistettä per termi, pyöristyy ylös lähimpään puolikkaaseen (esim 3 oikein on 2,5p)**

### b) Tee luokalle Palkkio JUnit testejä...

```java
@Test
public void testSummaNormaali() {
    Palkkio palkkio = new Palkkio(6, 10);
    assertEquals(60, palkkio.summa());
}
					
@Test
public void testSummaTuntejaNegatiivinen() {
    Palkkio palkkio = new Palkkio(-6, 10);
    assertEquals(0, palkkio.summa());
}
    
@Test
public void testSummaTuntipalkkanegatiivinen() {
    Palkkio palkkio = new Palkkio(6, -10);
    assertEquals(0, palkkio.summa());
}
    
@Test
public void testSummaTuntejaJaTuntipalkkaNegatiivinen() {
    Palkkio palkkio = new Palkkio(-6, -10);
    assertEquals(0, palkkio.summa());
}
```
**1p jos summan paluuarvo on testattu oikein tehtävän ensimmäisessä osassa, 1p jos palkkiossa testattu sekä tunnit negatiivisina lukuina, että tuntipalkka negatiivisina lukuina tehtävän toisessa osassa. Se onko yhdessä testissä useampi assertti ei vaikuta arvosteluun.**

### c) Tee JUnit-testi luokan Henkilo...

```java
@Test
public void testPalkatYhteensa() {
    Henkilo henkilo = new Henkilo("Arto", "Opettaja");
    henkilo.lisaaPalkkio(new Palkkio(1, 10));
    henkilo.lisaaPalkkio(new Palkkio(1, 30));
    assertEquals(40, henkilo.palkatYhteensa());
}
```

**1p jos kutakuinkin sama kuin esimerkissä, muutoin 0p.**

## 2 (Leo)

### (a)

Lähtökohtaisesti täydet pisteet, joista rokotettu lähtökohtaisesti puoli pistettä per virhe, kuitenkin siten että esim. kaksi hyvin pientä virhettä laskettiin yhdeksi keskikokoiseksi virheeksi.

#### Yleisimpiä virheitä

 - Puuttuva luokka
 - Puuttuva osallistumismääre
 - Perinään/laajennuksen nuoli väärin päin
 - Perinnän/laajennuksen nuoli väärää tyyppiä
 - Luokat alleviivattu olio-kaavion tapaan
 - Ei lajien välistä vihollissuhdetta
 - Vihollissuhde väärin, esim. yksittäisten eliöiden eikä lajien välillä
 - Terrarion ainoa eliö rikkoo järjestelmän (Kaikkien täytyy olla laumassa, mutta laumassa vähintään 2 jäsentä)
 - Liikkuva eliö kuuluu `*` laumaan ja jokaisessa laumassa tasan 1 liikkuva eliö (osallistumisrajoitteet väärin päin)

Vihollissuhteesta ja laumaan kuulumisessa hyväksyttiin monia mahdollisia osallistumisrajoitteita. Samoin `Terraario` luokan puutteesta ei sakotettu. `Eliö` - `Laji` yhteyteen ei vaadittu kompositiota, vaikka siihen tehtävänannossa vihjattiinkin.

#### Kaavio

![](http://yuml.me/56c0b499)

### (b)

#### Oliokaavio (1p)

##### Arvostelu

- Luokat olemassa: 0.5p
- Oikeat yhteydet: 0.5p

Testiluokan puuttumisesta ei sakotettu. Pääohjelmaa ei tarvinnut merkitä. Käytännössä yhteyksistä haluttiin `<<create>>` -yhteys `Henkilohallinto`-luokasta `Palkkio`-luokkaan, sekä muiden yhteyksien osalta "jotain järkevää". 

##### Yleisimmät virheet

 - Ei `<<create>>` -nuolta `Henkilohallinto`-luokasta `Palkkio`-luokkaan
 - `<<use>>` -tyyppinen nuoli `Henkilohallinto`-luokasta `Palkkio`-luokkaan
 - `Palkanlaskija` - `Henkilohallinto` -komposition puute (tämän saattoi korvata myös kommentilla)
 - Erinäisiä ongelmia osallistumisrajoitteissa

## 3 (Matti)

### (a)

#### Käyttäjät 
* Product owner
* Testaja
* Ohjelmoija
* Scrum master
* Toiminnanohjausjärjestelmä

**0.5 pistettä jos kaikki oikein**

#### Käyttötapaukset

**Product owner**
* Valitse iteraation tehtävät
  * esiehto: iteraatio alkamassa ja tehtävälista epätyhjä
* Lisää tehtävä backlogiin

**Testaaja**
* Määrittele tehtävälle hyväksymätesti 

**Ohjelmoija**
* Anna tehtävälle työmääräarvio

**Scrum master**
* Määrittele tehtävälle vastuulliset ohjelmoijat ja testaajat
* Päivitä tehtävään liittyvää statusta
 * esiehto: tehtävä on valittu iteraatioon

**Scrum master ja toiminnanohjausjärjestelmä**
* Luo raportti iteraatiosta
  * esiehto: iteraatio päättynyt
  * käyttötapauksen kulku: luodaan raportti ja siirretään se toiminnanohjausjärjestelmään

**2 pistettä jos kaikki identifioitu ja kuvattu joko nimeämisen avulla tai muuten riittävän tarkasti**

#### Kaavio

![](http://yuml.me/46cc36bf)

**0.5 pistettä jos järkevästi tehty**

### (b)

1 piste jos tehty järkevästi sisältäen seuraavat osat:
* käyttötapauksen nimi
* osallistujat
* esiehto
* jälkiehto
* käyttätapauksen kulku 
* poikkeuksellinen toiminta


## 4 (Petri)

### Eräs malliratkaisu

![](http://yuml.me/fb50ee08)

Yllä kuvatun malliratkaisun lisäksi myös erilaisilla ratkaisuilla oli mahdollisuus täysiin pisteisiin; tehtävästä sai täydet pisteet kaaviolla, missä oleellisimmat käsitteet ja yhteydet oli merkitty järkevällä tavalla ja mahdolliset muut käsitteet ja yhteydet virheettömällä ja mielekkäällä tavalla. Yksittäisistä epäoleellisista pikkuvirheistä ei vähennetty pistemäärää.

Pistemäärää vähennettiin yleisesti maksimista seuraavasti (kuitenkin niin, että minimipistemäärä oli 0):

* Toiminnallisia suhteita kuvattuna: vähennys ½—1 pistettä
* Oleellisia käsitteitä (Tehtävä, Ohjelmoija, Testaaja, Iteraatio, Hyväksymistesti) puuttui tai niiden merkinnät olivat ongelmallisia: vähennys ½—4 pistettä
* Pieniä merkintävirheitä, puutteita osallistumisrajoitteissa: vähennys ½ pistettä

Tarkka vähennysmäärä riippui virheiden määrästä ja siitä, miten keskeisessä osassa ne olivat vastauksessa. Erityisesti osallistumisrajoitteiden osalta hyväksyttiin ilman pistevähennöstä erilaisia ratkaisuja.