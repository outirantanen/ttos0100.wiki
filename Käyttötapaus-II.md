## Opinnäytetyön lataaminen järjestelmään

Kun opinnäytetetyön etenenminen on tietyssä pisteessä, opiskelijan tulee ladata se järjestelmään, jotta saa toteutuksesta alustavaa palautetta sekä helpottamaan ohjaustapahtumaa työtä.

###Laatija	Outi Rantanen

  * 17.3.2017 / 0.1.2
  * Opn lataus järjestelmään.
	
### Käyttäjäroolit

  * rooli 1	Lataaja	Luku- ja kirjoitusoikeudet
  * rooli 2	Tietokanta	Luku- ja kirjoitusoikeudet
  * rooli 3	Admin	        Kaikki oikeudet

### Esitiedot/ehdot	

  * Järjestelmään on ennalta tallennettu generoitu salasana, sekä käyttäjänimi. Uusi salasana luodaaan kirjautumisen yhteydessä. Järjestelmä tarkistaa, että uusi salasana vastaa sille asetettuja ehtoja. Uuden salasanan luonnin yhteydessä luodaan myös käyttäjätunnusta vastaava ID, joka myöhemmin on ID, jolla opinnäytetyötä käsitellään järjestelmän sisällä.

### Käyttötapauksen kuvaus

  * 1	Opiskelija kirjautuu järjestelmään automaattisesti generoidulla salasanalla.
  * 2	Järjestelmä tarkistaa, että käyttäjätunnus ja salasanan täsmäävät.
  * 3	opiskelija syöttää uuden salasanan järjestelmään.
  * 4	Järjestelmä tallentaa hyväksytyn salasanan kantaan ja ilmoittaa käyttäjälle tietojen tallennuksen onnistumisesta.	

### Poikkeukset
 
   * P1	

Uusi annettu salasana ei vastaa salasanan uudelleenkirjoitus - kohdassa olevaa salasanaa. Järjestelmä pyytää käyttäjää syöttämään salasanat uudelleen.


   * P2

Järjestelmä ei hyväksy generoitua salasanaa tai kayttäjätunnusta ensimmäisen sisäänkirjautumisen yhteydessä. Järjestelmä pyytää käyttäjää kirjoittamaan käyttäjätunnuksen sekä sanlasanan uudelleen. Jos tilanne ei korjaannu, otetaan yhteys ylläpitoon. 
	
### Lopputulos	

Opiskelija saa luotua järjestelmään uuden salasanan. Salasanan tallennetaan kantaan salattuna. Opiskelija voi edetä järjestelmän käytössä.	

### Käyttötiheys

Lopullisessa versiossa muutoksia tehdään noin 2500 vuodessa, muutoksia tehdään alle 10 päivässä.

### Muuta	


# Lähde

Tämä wiki-dokumentin runko pohjautuu [Julkisenhallinnon suosituksiin](http://www.jhs-suositukset.fi/web/guest/jhs/recommendations/173)

Kiitokset alkuperäisen tekijöille!
