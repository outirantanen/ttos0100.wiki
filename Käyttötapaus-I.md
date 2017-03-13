## Salasanan vaihtaminen

Ensimmäisellä sisäänkirjautumiskerralla salasana vaihdetaan uuteen omaan salasanaan. 

###Laatija	Outi Rantanen

  * 28.2.2017 / 0.1.2
  * Sisäänkirjautuminen/Salasanan hallinta
	
### Käyttäjäroolit

  * rooli 1	Kirjautuja	Luku- ja kirjoitusoikeudet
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


HUOM! Poikkeukset numeroidaan ja kukin sijoitetaan omaan ”lokeroon” ”, jotta niihin voidaan viitata tekstikuvauksesta.(Esim. P1) 
Poikkeukseen kirjoitetaan vain poikkeus, ei tilannetta/käsittelysääntöä, joka johtaa poikkeukseen, ne on kirjoitettu tekstikuvaukseen tai tarvittaessa käsittelysääntöön. 

Oletusarvoisesti käyttötapauksen suoritus keskeytyy poikkeukseen. Jos ei, siitä on mainittava.

  * P2	
	
### Lopputulos	

Kuvataan mikä on käyttötapauksen lopputulos. Esim. Asiakkaan tietoja on päivitetty. Tiedot on tallennettu tietokantaan. Asiakkaalle on lähetetty vahvistus tietojen päivittämisestä.
Muut vaatimukset v1	Kuvataan mitä muita vaatimuksia käyttötapaukselle asetetaan toiminnallisten vaatimusten lisäksi.
Esim. Asiakastietojen haku perustietorekisteristä ei saa kestää yli 25sek.
v2	
v3	

### Käyttötiheys	Kuvataan, kuinka usein käyttötapausta suoritetaan..

Esim. Muutoksia tehdään n.100/päivässä

### Muuta	Kuvataan muita käyttötapaukseen liittyviä oleellisia tietoja, kuten avoimia asioita, viittauksia käytettäviin koodistoihin jne.



# Lähde

Tämä wiki-dokumentin runko pohjautuu [Julkisenhallinnon suosituksiin](http://www.jhs-suositukset.fi/web/guest/jhs/recommendations/173)

Kiitokset alkuperäisen tekijöille!
