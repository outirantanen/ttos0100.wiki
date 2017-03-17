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

Toista seuraavat testiaskeleet palvelun kuormitusasteilla 30%, 50% ja 80%

| Testiaskel | Odotettu tulos |
| ---------- | -------------- |
| 1: Kirjaudu väärällä tunnuksella. | Kirjautuminen ei onnistu. |
| 2. Kirjaudu väärällä tunnuksella. | Kirjautuminen ei onnistu. |
| 3. Syötä kenttiin muitakin merkkejä kuin vaatimusmäärittelyssä mainitut merkit/numerot. | Merkkejä ei lähetetä palvelimelle. |
| 4. Jätä toinen kentistä tyhjäksi. | Kirjautuminen ei onnistu. |
| 5. Jätä molemmat kentätä tyhjiksi. | Kirjautuminen ei onnistu. |
| 6. Kirjaudu ulkopuolisesta verkosta. | Kirjautuminen ei onnistu. |
| 7. Salasana unohtunut. | Uusimisprosessi käynnistyy. |
| 8. Lisää salasana paste -toiminnolla. | Kirjautuminen ei onnistu. |
| 9. Kirjaudu oikeilla tunnuksilla. | Kirjautuminen onnistuu. |
| 10. Avaa usea välilähti kohteeseen ja kirjaudu sisään. | Kirjautuminen ei onnistu. |
| 11. Mittaa kauan kirjautuminen kestää. | Palvelinvastaus alle 3s. |


### Huomioitava testin aikana

 * *Huomioi:* HTTPS :D 

### Testin lopputilanne (End-State)

1-2: Kirjautuminen onnistuu vain valideilla tunnuksilla JAMKin omasta verkosta.           
3: Palvelimelle ei välitetä viestiä.       
4-6: Kirjautuminen ei onnistu.      
7: Salasanan uusimisprosessi käynnistyy.      
8: Kirjautuminen ei onnistu.      
9: Kirjautuminen onnistuu.       
10: Kirjautuminen ei onnistu.        
11: Vasteaika alittuu.           


### Testin "tuomio"/tulos (Pass/Fail Criteria):

| 1: Tarkista, että kirjautuminen ei onnistu väärällä käyttätunnuksella. |  |
| ---------- | -------------- |
| PASS Kirjautuminen ei onnistu. | FAIL Kirjautuminen onnistuu. |

| 2: Tarkista, että kirjautuminen ei onnistu väärällä salasanalla. |  |
| ---------- | -------------- |
| PASS Kirjautuminen ei onnistu. | FAIL Kirjautuminen onnistuu. |

| 3: Tarkista, että kirjautumiskenttiin voi syöttää vain validit merkit/numerot. |  |
| ---------- | -------------- |
| PASS: Muiden merkkirivien lähettäminen palvelimelle ei onnistu. | FAIL: Merkkien lähettäminen onnistuu. |

| 4: Testaa, jos toinen kirjautumiskentistä on tyhjä. |  |
| ---------- | -------------- |
| PASS Kirjautuminen ei etene. | FAIL Kirjautuminen etenee. |

| 5: Testaa, jos molemmat kirjautumiskentistä on tyhjä. |  |
| ---------- | -------------- |
| PASS Kirjautuminen ei etene. | FAIL Kirjautuminen etenee. |

| 6: Testaa, jos yhteys ulkopuolisesta verkosta. |  |
| ---------- | -------------- |
| PASS Kirjautuminen ei onnistu. | FAIL Kirjautuminen onnistuu. |

| 7: Testaa, jos salasana unohtunut. |  |
| ---------- | -------------- |
| PASS Salasanan muutospyyntö etenee. | FAIL Salasanan muutospyyntö ei etene. |

| 8: Testaa, että kenttiin ei voi copy/pasteta. |  |
| ---------- | -------------- |
| PASS Salasana kenttään ei voi kopioida | FAIL Salasanakenttään voi kopioida. |

| 9: Testaa, että sisäänkirjautuminen onnistuu validilla salasanalla ja tunnuksella. |  |
| ---------- | -------------- |
| PASS Kirjautuminen onnistuu. | FAIL Kirjautuminen ei onnistu. |

| 10: Testaa kirjautuminen, jos kirjautujalla usea ikkuna auki kohteeseen. |  |
| ---------- | -------------- |
| PASS Kirjautuminen ei onnistu. | FAIL Kirjautuminen onnistuu. |

| 11: Tarkista että kirjautumiseen kuluva aika ei ylitä 3 sekunnin rajaa. |  |
| ---------- | -------------- |
| PASS: Palvelinvastauksen aika ei ylity. | FAIL: Aika Ylittyy. |

