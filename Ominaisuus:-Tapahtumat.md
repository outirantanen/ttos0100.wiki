# Tapahtumien seuraaminen ja lokitiedot
```
Ominaisuuden vastuuhenkilö: Ode
Status (Ehdotus)
```
### Kuvaus
```
Järjestelmän turvallisuuden vuoksi, kirjautumistiedot, ajat 
sekä tapahtumat tallentuvat järjestelmään. Järjestelmässä on 
jälitettävissä, kuka järjestelmän on kirjautunut, mistä ja 
milloin. Järjestelmä myös seuraa tapahtumat: lataukset, 
kommentit, tietojen selailut ja kenen tietoja on käsitelty.
```

### Tärkeimmät ominaisuusten liittyvät käyttötapaukset (Use Cases)

* [Use Case x](https://github.com/outirantanen/ttos0100/wiki/K%C3%A4ytt%C3%B6tapaus-I)


### Mahdolliset käyttäjätarinat (User Storys)
```
Järjestelmän turvallisuuden ja luotettavuuden kannalta on 
oleelista seurata ja tallentaa lokitietoja.
```

### Ominaisuuteen liittyvät toiminnalliset vaatimukset
```
Käyttäjä ei pysty poistamaan tai näkemään lokitietoja.
```
### Ominaisuuteen liittävät ei-toiminnalliset vaatimukset
```
1. Järjestelmän logitietoja seurataan automatisoidusti, 
   useat kirjautumisyritykset tietyllä käyttäjätunnuksella 
   eivät ole sallittuja. Järjestelmä lukitsee ulos käyttäjän.

2. Järjestelmä havaitsee poikkevan suuret liikennemäärät.
```

### Ominaisuuteen liittyvät rajaukset
```
Lokitietoja voi hakea järjestelmästä vain ylläpidon toimesta.
```

### Ominaisuuuteen liittyävät testitapaukset

| Testi  | Testin lähde  | Kuka vastaa  |
|:-: | :-:|:-:|
| [Testitapaus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-testitapaus.md)  | Use Case 1  |  |
| [Testitapaus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-testitapaus.md)  |  |  |
| [Testitapaus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-testitapaus.md)  | Use Case 2 |  |
| [Testitapaus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-testitapaus.md)  | Vaatimus REQ001 |  |
| [Testitapaus 5](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-testitapaus.md)  |  |  |
| [Testitapaus 6](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-testitapaus.md)  |  |  |


###  Aikataulu

| Status | |
|:----:|:----:|
| Hyväksytty/ Hylätty | - |



