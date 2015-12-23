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

Testiluokan puuttumisesta ei sakotettu. Pääohjelmaa ei tarvinnut merkitä. Käytännössä yhteyksistä haluttiin `<<create>>` -yhteys `Henkilohallinto`-luokasta `Palkkio`-luokkaan, sekä muiden yhteyksien osalta "jotain järkevää". Kompositiot ("mustat salmiakit") vaikuttivat arvosteluun vain jos ne olivat esim. väärään suuntaan tai muutoin "selvästi väärin".

##### Yleisimmät virheet

 - Ei `<<create>>` -nuolta `Henkilohallinto`-luokasta `Palkkio`-luokkaan
 - `<<use>>` -tyyppinen nuoli `Henkilohallinto`-luokasta `Palkkio`-luokkaan
 - `Palkanlaskija` - `Henkilohallinto` -komposition puute (tämän saattoi korvata myös kommentilla)
 - Erinäisiä ongelmia osallistumisrajoitteissa

##### Kaavio

![](http://yuml.me/aff8ba19)

#### Sekvenssikaavio (4p)
##### Arvostelu

Tehtävässä oli käytännössä kolme ala-osioita joista sai pisteitä seuraavasti:

 - 1p `HenkilostoHallinto` -olion luomisesta ja `henkilo`iden lisäämisestä
 - 2p `lisaaTunteja()` kutsuista
   - ½p Nimen selvittämisestä
   - ½p Viran selvittämisestä
   - ½p Tuntipalkan selvittämisestä
   - ½p Palkkion luomisesta ja henkilölle lisäämisestä
 - 1p `raportoi()` kutsusta
   - ½p henkilön sisäisestä `palkatYhteensa()`-kutsusta
   - ½p henkilön palkkioiden `summa()` kutsujen iteroinnista

##### Yleisimmät virheet

 - `HenkilostoHallinto` konstruktorikutsu ei luonut `Palkanlaskin` -oliota (-½p)
 - `lisaaTunteja()` oli kirjoitettu ilman looppeja siten että osa kutsuista ei näkynyt kaaviossa
   - Yleensä tämä tarkoitti `Henkilo` luokan `getNimi()` metodin kutsuja
   - Mikäli kutsussa `lisaaTunteja("Arto", 3)` ei kutsuttu lopuksi Sasun `getNimi()`-metodia, annettiin se anteeksi eikä tästä menettänyt pisteitä. `lisaaTunteja("Sasu", 20)` kutsun aluksi tuli kuitenkin merkitä kutsu Arton `getNimi()`-metodiin.
   - Mikäli Sasun `lisaaTunteja()` kutsun tilalle oli kirjoitettu vain "Sama kuin yllä" tai jotain vastaavaa ilman **mitään** mainintaa muutoksista, tulkittiin asia kirjaimellisesti. Käytännössä tämä tarkoitti yleensä ½p rokotusta.
 - `lisaaTunteja()` oli kirjoitettu loopeilla niin, että looppi teki jotain muuta kuin tehtäväannon koodi. Esim. molemmissa kutsuissa lisättiin tunteja molemmille henkilöille. Käytännössä `loop` pohjaisen ratkaisun oikeellisuus vaati sisäkkäiset `loop` ja `alt`/`opt` lohkot. Mikäli kohta oli muuten oikein, tästä sakotettiin ½p.
 - `raportoi()` oli joko jäänyt kokonaan pois, tai henkilön sisäiset ja palkkioihin kohdistuvat kutsut puuttuivat.
 - Erilaisista syntaksivirheitä (nuolet väärään suuntaan, väärää tyyppiä, lähtevät väärästä paikasta, ei metodikutsuja nuolten päällä jne.) sakotettiin virheen vakavuuden ja kattavuuden mukaan. 

##### Kaavio

![](https://www.websequencediagrams.com/cgi-bin/cdraw?lz=CiI6UGFhb2hqZWxtYSItPiorImhhbGxpbnRvOiI6IG5ldyBIZW5raWxvc3RvSAATBygpCgAbCy0-KiJwYWxrYW5sYXNraW4AMAhQAAkLACMPLT4tAGsNOiAiIgoKbm90ZSBsZWZ0IG9mIAARD1DDpMOkAIEgB2FuIHBhbGFhdmF0IFxucmV0dXJuLW51b2xldCB2b2kgaHl2aW4gXG5qw6R0dMOkw6QgcG9pcy4gTmUgbwAuBnTDpHNzw6QgbMOkaGlubsOkIHBpaXJ0by0AggIHbiBcbnJham9pdHVzdGVuIHRha2lhCgCCHBAAgh0ObGlzYWEAgiUHKCJBcnRvIiwgImFzc2lzdGVudHRpIgCCJRFhcnRvOgCCWAcAgl8OAB0kAIIvFgB5K1Nhc3UiLCAicHJvZmVzc29yAIEQE3Nhc3UAgQsYAB8hAGo4VHVudGVqYQCCPQkzAIRhDysAgioQZ2V0TmltaSgpCgCCRg4AhGQFAIVEDACDEgYALCJWaXJrYQAsIwCDUwwAgRQQAIYEEHR1bnRpUGFsa2thKACECBAAhjIOAIEmETIwAIZdFGtpbzEAhmEMa2lvKDMsIDIwAIcQDwCEWBAAhSUFACkIAEEIAIJSEQCDaw8AglgLAIQHDQCCURIAhFIFAIM6TgCFIwcAgUkRAIM5UACBKUsAgi0VAIROCQCCJB8AhwcLAIQpLQCHPA4AhDYfNQCEPRgyAIRFEDIwLCA1AIRFEQCIDA8AhEIUMgCIcUFyYXBvcnRvaSgpCmxvb3Agam9rYWlzZWxsZQCNEAhsbGUKICAgIACIBB4APQsAKAUAiBkOAIhAEgCNTAV0WWh0ZWVuc2EALwcAfQUAjggHbgCAfwwAhwcHAIEDCABMFgCHJwxzdW1tAE4IAIE4BQCHRgoAjhgFAIwLDzYwAIFeBWVuZACBKhQAGxZlbmQAjlEj&s=qsd)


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