### Testitapaus ID  : TCID1234

  * Testitapauksen suunnittelija: Ode
  * Testitapauksen hyväksyjä: TestiPomo
  * Luontipvm : 16.03.2017

### Päivityshistoria

* versio 1.2 - 30.03.2016 - Ode - Kirjautumisen autentikointi päivitetty
* versio 1.1 - 22.03.2016 - Ode - Tyhjät linkit korjattu toimiviksi
* versio 1.0 - 24.12.2015 - TestiPomo - testitapaus hyväksytty
* versio 0.1 - 26.06.2015 - Ode - testitapaus luotu

### Testin kuvaus

1: Tarkista, että kirjautuminen ei onnistu väärällä käyttätunnuksella.     
2: Tarkista, että kirjautuminen ei onnistu väärällä salasanalla.     
3: Tarkista, että kirjautumiskenttiin voi syöttää vain vaatimusmäärittelyssä mainitut merkit/numerot.      
4: Testaa, jos kentät tai toinen kirjautumiskentistä on tyhjä.       
5: Testaa, jos yhteys ulkopuolisesta verkosta.       
6: Testaa, jos salasana unohtunut.      
7: Testaa, että kenttiin ei voi copy/pasteta.          
8: Testaa, että eri alustoilla käytettäessä elementtejä ei katoa käyttöliittymästä.      
9: Testaa, että sisäänkirjautuminen onnistuu validilla salasanalla ja tunnuksella.       
10: Testaa kirjautuminen, jos kirjautujalla usea ikkuna auki kohteeseen.        
11: Tarkista että kirjautumiseen kuluva aika ei ylitä 3 sekunnin rajaa alle palvelun ollessa kuormitettu alle 80 %.       


### Testin tavoite

1: Tarkista, että kirjautuminen ei onnistu väärällä käyttätunnuksella.

Optimaalisesti kirjautuminen onnistuu vain validilla tunnuksella.

2: Tarkista, että kirjautuminen ei onnistu väärällä salasanalla.

Opitimaalisesti kirjautuminen onnistuu vain validilla salasanalla.

3: Tarkista, että kirjautumiskenttiin voi syöttää vain vaatimusmäärittelyssä mainitut merkit/numerot.

Muiden merkkirivien lähettäminen palvelimelle ei tule onnistua. Huomioi määrittelyssä salasanan maksimipituus.

4: Testaa, jos kentät tai toinen kirjautumiskentistä on tyhjä.

Kirjautuminen ei voi edetä, jos toinen tai molemmat kentätä tyhjiä.

5: Testaa, jos yhteys ulkopuolisesta verkosta.

Kirjautuminen ei tule onnistua tuntemattomista verkoista.

6: Testaa, jos salasana unohtunut.

Toimiiko salasanan muutospyyntö.

7: Testaa, että kenttiin ei voi copy/pasteta.

Salasana tulee syöttää käsin. Salasanan kirjoittaminen tulee kestää vähintään 1.0 s.

8: Testaa, että eri alustoilla käytettäessä elementtejä ei katoa käyttöliittymästä.

Sivuston tulee skaalautua niin, että elementit eivät katoa tai toiminnallisuus muutu.

9: Testaa, että sisäänkirjautuminen onnistuu validilla salasanalla ja tunnuksella.

Kirjautumisen tulee onnistua oikealla tunnuksella ja salasanalla.

10: Testaa kirjautuminen, jos kirjautujalla usea ikkuna auki kohteeseen.

Järjestelmä ei hyväksy käyttämistä useassa välilehdessä. 

11: Tarkista että kirjautumiseen kuluva aika ei ylitä 3 sekunnin rajaa alle palvelun ollessa kuormitettu alle 80 %.

Kirjautuminen tulee aloittaa alusta, jos palvelimelle lähetetyt pyynnöt kestävät liian kauan.

### Linkit

  * Vaatimus: [REQID10202]() Kirjautuminen   
  * Käyttötapaus: [UC12345](https://github.com/outirantanen/ttos0100/wiki/K%C3%A4ytt%C3%B6tapaus-I)
  * Ominaisuus: [Kirjautuminen](https://github.com/outirantanen/ttos0100/wiki/Ominaisuus:-kirjautuminen)

### Alkutilanne (Pre-state): 

Palvelu saavutettavissa, Kuormitusgeneraattori asennettu, kirjautumistunnus luotu, salasana generoitu, ajanmittaus mahdollista.


### Testiaskeleet (Test Steps)

1:
Toista seuraavat testiaskeleet palvelun kuormitusasteilla 30%, 50% ja 80%

| Testiaskel | Odotettu tulos |
| ---------- | -------------- |
| 1. Aseta palvelun kuormitus | Kuormitus muuttuu asetetuksi |
| 2. Mittaa kirjaantumiseen kuluva aika |  |
| 3. Kirjaudu ulos palvelusta | Palvelusta uloskirjautuminen onnistuu |

1: Tarkista, että kirjautuminen ei onnistu väärällä käyttätunnuksella.
2: Tarkista, että kirjautuminen ei onnistu väärällä salasanalla.
3: Tarkista, että kirjautumiskenttiin voi syöttää vain vaatimusmäärittelyssä mainitut merkit/numerot.
4: Testaa, jos kentät tai toinen kirjautumiskentistä on tyhjä.
5: Testaa, jos yhteys ulkopuolisesta verkosta.
6: Testaa, jos salasana unohtunut.
7: Testaa, että kenttiin ei voi copy/pasteta. 
8: Testaa, että eri alustoilla käytettäessä elementtejä ei katoa käyttöliittymästä.
9: Testaa, että sisäänkirjautuminen onnistuu validilla salasanalla ja tunnuksella.
10: Testaa kirjautuminen, jos kirjautujalla usea ikkuna auki kohteeseen.
11: Tarkista että kirjautumiseen kuluva aika ei ylitä 3 sekunnin rajaa alle palvelun ollessa kuormitettu alle 80 % 

| Testiaskel | Odotettu tulos |
| ---------- | -------------- |
| 1. Aseta kosteuden hälytysraja 50%:iin | Hälytysraja muuttuu näytöllä |
| 2. Nosta kosteus yli 50%:in | Järjestelmä lähettää hälytyksen käyttäjälle |
| 3. Laske kosteus alle 50%:in | Järjesteläm lähettää hälytyksen peruutuksen |


### Huomioitava testin aikana

esim
 * *Huomioi:* esim. Kirjautumisen aikana näyttö ei välky
 * *Huomioi:* esim. Tervetuloviesti ilmestyy välittömästi (alle 1s)

### Testin lopputilanne (End-State)

esim 1:
 - Jokainen kirjaantuminen onnistui

esim 2:
 - Järjestelmässä ei ole päällä kosteushälytystä

### Testin "tuomio"/tulos (Pass/Fail Criteria):

esim 1:

PASS Kirjaantumiseen kului aikaa =< 3 sekuntia

FAIL Kirjaantumiseen kului aikaa  > 3 sekuntia

esim 2:

PASS: hälytysrajan pystyi asettamaan ja hälytys lähetettiin määriteltyyn numeroon rajan ylittyessä

FAIL: hälytystä ei lähetetty