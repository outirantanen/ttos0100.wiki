# Kirjautuminen
```
Ominaisuuden vastuuhenkilö: Ode
Status (Ehdotus)
```
### Kuvaus

```
Ensimmäiusellä kirjauduttaessa käyttäjätunnuksena toimii opiskelijasähköpostiosoite 
ja salasana ensimmäiselle kirjautumiselle on luoto generaattorilla, samaan tapaan 
kuin ammattikorkeakoulun opiskelijakohtaiseen SQl- kantaan kirjauduttaessa.
```

### Tärkeimmät ominaisuusten liittyvät käyttötapaukset (Use Cases)

 [Kirjautuminen: Use Case](https://github.com/outirantanen/ttos0100/wiki/K%C3%A4ytt%C3%B6tapaus-I)


### Käyttäjätarinat (User Storys)
```
 Käyttäjä (opiskelija) kirjautuu järjestelmään ensimmäistä kertaa.
 Ylläpidon tehtävän on varmistaa onnistunut/turvallinen sisäänkirjautuminen.
```
### Ominaisuuteen liittyvät käyttöliittymänäkymät tai prototyyppi

![Login](https://github.com/outirantanen/ttos0100/blob/master/kirjautuminen.PNG)
[Prototyyppi](https://www.fluidui.com/editor/live/preview/p_EPCgBALJlfZJKhl5tbBRkq9GTTqk6Pv4.1487257549446)


### Ominaisuuteen liittyvät toiminnalliset vaatimukset
```
1. Käyttäjä ohjataan kirjautumisen jälkeen sivustolle, jolla salasana vaihdetaan
2. Salasanan tallentuu kanataan salattuna
```
### Ominaisuuteen liittävät ei-toiminnalliset vaatimukset
```
Salasanan voi luoda vain kerran ensimmäisen kirjautumisen yhteydessä.
```
### Ominaisuuteen liittyvät rajaukset
```
Salasanalla on pituus - ja merkkivaatimuksia
```

### Ominaisuuuteen liittyävät testitapaukset

| Testi  | Testin lähde  | Kuka vastaa  |
|:-: | :-:|:-:|
| [Kirjautumisprosessi](https://github.com/outirantanen/ttos0100/wiki/Testaus:-Kirjautumisprosessi)  | Use Case 1  | Ode |
| [Testitapaus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-testitapaus.md)  |  |  |
| [Testitapaus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-testitapaus.md)  | Use Case 2 |  |
| [Testitapaus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-testitapaus.md)  | Vaatimus REQ001 |  |
| [Testitapaus 5](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-testitapaus.md)  |  |  |
| [Testitapaus 6](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-testitapaus.md)  |  |  |


###  Aikataulu

| Status | |
|:----:|:----:|
| Hyväksytty/ Hylätty | - |



