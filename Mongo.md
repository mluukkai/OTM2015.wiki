## 6

Dokumentit joihin liittyy vähintään 5 euron alennus

```javascript
{
  "alennus": { "$gte" : 5 }
}
```

jotka sisältävät tuotteita, joiden tuoteryhmä on alkoholijuoma

```javascript
{
  "ostokset.tuote.tuoteryhma": "alkoholijuoma"
}
```

jotka sisältävät jotain tuotetta vain yhden kappaleen

```javascript
{
  "ostokset.lukumaara": 1
}
```

jotka sisältävät yli 20 kappaletta samaa tuotetta (voit olettaa että samat tuotteet ovat aina saman ostos-alidokumentin sisällä)

```javascript
{
  "ostokset.lukumaara": { "$gte": 20 }
}
```

jotka sisältävät vähintään yhden Koffin valmistaman tuotteen

```javascript
{
  "ostokset.tuote.valmistaja": "Koff"
}
```

jotka sisältävät vähintään yhden Koffin valmistaman alkoholituotteen

```javascript
{
  "ostokset":{
     "$elemMatch": {
         "tuote.valmistaja": "Koff",
         "tuote.tuoteryhma": "alkoholijuoma"
      }
  }
}
```

## 7

listaa kaikki asiakkaat, joille ei ole toimitettu jo maksettuja ostoksia (listaa siis pelkät asiakkaan tiedot)

```javascript
[
 {
    "$match": {
      "maksettu": true
    }
 },
 {
    "$match": {
      "toimitettu": false
    }
 },
 {
    "$project": {
      "asiakas": 1
    }
 }
]
```

listaa Arto Vihavaisen ostamat tuotteet ja niiden lukumäärät (älä siis näytä myyntitapahtumista muuta kuin alidokumentti ostokset, älä myöskään näytä dokumenttien _id-kenttiä)

```javascript
[
 {
    "$match": {
      "asiakas.nimi": {
        "etunimi": "Arto",
        "sukunimi": "Vihavainen"
      }
    }
 },
 {
    "$project": {
      "ostokset": 1,
      "_id": 0
    }
 }
]
```

listaa Arto Vihavaisen ostamat tuotteet, mutta ei niiden lukumääriä

```javascript
[
 {
    "$match": {
      "asiakas.nimi": {
        "etunimi": "Arto",
        "sukunimi": "Vihavainen"
      }
    }
 },
 {
    "$project": {
      "ostokset.tuote": 1,
      "_id": 0
    }
 }
]
```

muuta edellistä listausta $unwind-operaation avulla, siten että useampia tuotteita ei enää ole saman ostoksen alla

```javascript
[
 {
    "$match": {
      "asiakas.nimi": {
        "etunimi": "Arto",
        "sukunimi": "Vihavainen"
      }
    }
 },
 {
    "$project": {
      "ostokset.tuote": 1,
      "_id": 0
    }
 },
 {
   "$unwind" : "$ostokset"
 }
]
```

Muuta edellisen tulosta $project-operaation avulla siten, että avaimesta ostokset päästään eroon

```javascript
[
 {
    "$match": {
      "asiakas.nimi": {
        "etunimi": "Arto",
        "sukunimi": "Vihavainen"
      }
    }
 },
 {
    "$project": {
      "ostokset.tuote": 1,
      "_id": 0
    }
 },
 {
   "$unwind" : "$ostokset"
 },
 {
    "$project": {
      "tuote" :"$ostokset.tuote"
    }
 }

]
```