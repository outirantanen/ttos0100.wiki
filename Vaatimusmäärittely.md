# Vaatimusmäärittely


### Sisällysluettelo

[Johdanto](https://github.com/outirantanen/ttos0100/wiki/Vaatimusm%C3%A4%C3%A4rittely#johdatus)       
[Palvelukuvaus](https://github.com/outirantanen/ttos0100/wiki/Vaatimusm%C3%A4%C3%A4rittely/#palvelukuvaus)                  
[Tilaaja ja toimittaja](https://github.com/outirantanen/ttos0100/wiki/Vaatimusm%C3%A4%C3%A4rittely/#vaatimusm%C3%A4%C3%A4rittelyty%C3%B6n-tilaaja)     
[Asiakastarina](https://github.com/outirantanen/ttos0100/wiki/Vaatimusm%C3%A4%C3%A4rittely/#asiakastarina)     
[Sidosryhmät ja profiilikuvaukset](https://github.com/outirantanen/ttos0100/wiki/Vaatimusm%C3%A4%C3%A4rittely/#sidosryhm%C3%A4t-stakeholders-ja-profiilikuvaukset-profile-descriptions)

0. [Sidosryhmät](https://github.com/outirantanen/ttos0100/wiki/Sidosryhm%C3%A4t)
1. [Opiskelija1](https://github.com/outirantanen/ttos0100/wiki/Profiili-I) 
2. [Opiskelija2](https://github.com/outirantanen/ttos0100/wiki/Profiili-II)
3. [Ohjaaja1](https://github.com/outirantanen/ttos0100/wiki/Profiili-III) 
4. [Ohjaaja2](https://github.com/outirantanen/ttos0100/wiki/Profiili-IV)
5. [Tilaaja](https://github.com/outirantanen/ttos0100/wiki/Profiili-V)
6. [Uhkaaja](https://github.com/outirantanen/ttos0100/wiki/Profiili-VI)
7. [Viranomainen](https://github.com/outirantanen/ttos0100/wiki/Profiili-VII)
     
[Sidosryhmäkuva](https://github.com/outirantanen/ttos0100/wiki/Vaatimusm%C3%A4%C3%A4rittely#sidosryhm%C3%A4kuva-stakeholder-map)      
[Asiakaspolku](https://github.com/outirantanen/ttos0100/wiki/Vaatimusm%C3%A4%C3%A4rittely/#asiakaspolku-customer-journey)     
[Touchpoint](https://github.com/outirantanen/ttos0100/wiki/Vaatimusm%C3%A4%C3%A4rittely/#touchpoint) 

[Yleinen käyttötapaus](https://github.com/outirantanen/ttos0100/wiki/Vaatimusm%C3%A4%C3%A4rittely/#yleiset-k%C3%A4ytt%C3%B6tapaukset-general-use-cases)  
1. [Kirjautuminen](https://github.com/outirantanen/ttos0100/wiki/K%C3%A4ytt%C3%B6tapaus-I)          
2. [Opinnäytetyön lataaminen järjestelmään](https://github.com/outirantanen/ttos0100/wiki/K%C3%A4ytt%C3%B6tapaus-II)       
                         
[Yleiset toiminnalliset vaatimukset](https://github.com/outirantanen/ttos0100/wiki/Vaatimusm%C3%A4%C3%A4rittely/#palveluun-liittyv%C3%A4t-toiminnalliset-vaatimukset-functional-requirements)      
[Yleiset ei-toiminnalliset vaatimukset](https://github.com/outirantanen/ttos0100/wiki/Vaatimusm%C3%A4%C3%A4rittely#palveluun-liittyv%C3%A4t-ei-toiminnalliset-vaatimukset-non-functional-requirements)       
[Palvelu MockUp](https://github.com/outirantanen/ttos0100/wiki/Vaatimusm%C3%A4%C3%A4rittely#palvelun-prototyyppi) 
 
1. [Prototyyppi](https://www.fluidui.com/editor/live/preview/p_EPCgBALJlfZJKhl5tbBRkq9GTTqk6Pv4.1487257549446) 
   
[Tärkeimmät ominaisuudet](https://github.com/outirantanen/ttos0100/wiki/Vaatimusm%C3%A4%C3%A4rittely#t%C3%A4rkeimm%C3%A4t-tunnistetut-ominaisuudet-features)   
 
1. [Kirjautuminen](https://github.com/outirantanen/ttos0100/wiki/Ominaisuus:-kirjautuminen)
2. [Tiedoston lataaminen järjestelmään](https://github.com/outirantanen/ttos0100/wiki/Ominaisuus:-opn-j%C3%A4rjestelm%C3%A4%C3%A4n)
3. [Tapahtumat](https://github.com/outirantanen/ttos0100/wiki/Ominaisuus:-Tapahtumat)
      
[Palvelun/ohjelmiston arkkitehtuuri](https://github.com/outirantanen/ttos0100/wiki/Vaatimusm%C3%A4%C3%A4rittely#palvelunohjelmiston-arkkitehtuuri)      
[Testaus ja laadunvarmistus](https://github.com/outirantanen/ttos0100/wiki/Vaatimusm%C3%A4%C3%A4rittely#testauksen-vaatimukset-testing-requirements)    

1. [Testaus: Kirjautuminen](https://github.com/outirantanen/ttos0100/wiki/Testaus:-Kirjautumisprosessi) 

[Lähteet](https://github.com/outirantanen/ttos0100/wiki/Vaatimusm%C3%A4%C3%A4rittely#dokumentit-standardit-ja-l%C3%A4hteet)      

## Johdatus

Toimeksiantona on rakentaa vaatimusmäärittely Jyväskylän ammattikorkeakoulun IT- instituutin opinnäytetyön käsittelyyn ja arvosteluprosessiin. Koko opinnäytetyön valmistumisprosessi on tarkoitus muokata kokonaan sähköiseksi. Kaikki opinnäytetyöhön liittyvät kaavakkeet ja sopimukset muokataan sähköiseen muotoon. Tämän prosessin toivotan parantavan opinnäytetöiden arvosteluprosessin tehokkuutta, joustavuutta ja laatua. Projektin toivotaan myös lisäävän arvosteluprosessin yhdenmukaisuutta ja helpottaa arvostelujem läpinäkyvyyttä. Sähköisen muodon toivon myös tuodan selkeyttää prosessin hahmottamiseen opiskelijalle, muutoksen jälkeen kaikki tarvittava tieto löytyy sähköisenä yhdestä paikasta ja opinnäytetyöpolusta tehdään järjestelmällinen polku, jota on helppo seurata aikataulutuksineen. Projektin on myös tarkoitus vähentää opinnäytetyön hallinnoliseen puoleen käytettävää aikaa ja resursseja.

Lopputuloksena tulisi olla joustava ja looginen polku, jonka hahmottaminen on selkeää, aikataulujen noudattaminen helppoa sekä prosessin seurattavuus helpottuu. Opiskelija pystyy kokoajan seuraamaan omaa etenimistään ja seuraavat prosessin vaiheet ovat helposti hahmotettavissa. Ohjaajien kannalta opiskelijan ohjaaminen helpottuu ja joustavuus lisääntyy, koska opinnäytetyön eteneminen on seurattavissa sähköisen palvelun kautta. Työn tilaajalle tehdään oma arviointilomake, jossa arvostelukriteeristö on esitetty selkeästi ja ymmärrettävästä esimerkkeineen.


### Palvelukuvaus

Kyseessä on palvelu, jonka avulla opinnäytetyö etenemistä sekä arvostelua voidaan toteuttaa ja seurata sähköisesti.

Palvelun käyttöoikeudet rajataan tarpeen vaatimalla tavalla (oppilasrekiskeri), järjestelmä vaatii kirjautumisen ja järjestelmään on mahdollista kirjautua vain koulun omasta opinnäytetyöverkosta tai VPN - yhteydellä. 

Palvelu vaatii yhdet oppilasrekisteriin, asioon, ja opinnäytetyö ohjautuvat automaattisesti plagiointijärjestelmän kautta, opinnäytetyö ei etene arvosteluvaiheeseen, ennenkuin se täyttää annetut kriteerit. Annettu kriteetilista löytyy järjestelmästä, ja jokainen kohta pitää hyväksy erikseen niin opiskelijan kuin ohjaajan toimesta. 

Palvelun ensirekisteröitymisen salasana luodaan satunnaisgeneraattorilla, ja se pitää muuttaa, ennenkuin järjestelmä antaa jatkaa prosessissa eteenpäin. Jokain opiskelija saa oman id:n joka kytketään opiskelijatunnukseen, opinnäytetyöhön ja omaan arviointiin. Ohjaava opettaja saa saman ID.n, jolla hän pääsee katsomaan tiettyä opinnäytetyöprosessia. Opiskelijan muita henkilötietoja ei säilytetä samassa kannassa.

### Vaatimusmäärittelytyön tilaaja

Vaatimusmäärittelyn tilaaja on Jyväskylän ammattikorkeakoulun IT- instittuutin opettaja Karo Saharinen. 

### Vaatimusmäärittelyn toimittaja

Vaatimusmääriettlyn toimittaa Ohjelmiston suunnittelu - ja testaus kurssin TTOS0100 - opiskelijat.

## Asiakastarina

Jyväskylän ammattikorkeakoulussa on noin 8000 opiskelijaa ja henkilöstöä noin 600. JAMK tarjoaa yrityksille asiantuntijapalveluita: testaus, kehittäminen, analyysi sekä koulutusta. Opetustyönaohella. JAMKista valmistuu vuosittain x - määrä oppilaita, opinnäytetöitä tulee arvosteltavaksi x määrä jokaiselle opettajalle vuosittain. Vertaisarviointia käytetään x määrässä opinnäytetöiden arvostelussa. Opinnäytetöiden keskiarvo on x. JAMKista valmistuneista x määrä jatkaa ylemmän tason tutkintoon.

## Sidosryhmät (Stakeholders) ja profiilikuvaukset (Profile descriptions)
[Sidosryhmät](Sidosryhmät)

### Profiili1

[Mr Opiskelija](https://github.com/outirantanen/ttos0100/wiki/Profiili-I)      

<img src = "http://free.clipartof.com/150/176-Free-Cartoon-Owl-Clipart.jpg" width ="200px"/>

### Profiili2

[Mrs Opiskelija2](https://github.com/outirantanen/ttos0100/wiki/Profiili-II)      

<img src = "http://downloadclipart.org/do-upload/clipart/2016-03/Cartoon_Penguin_clip_art.jpg" width ="200px"/>


### Profiili3
 [Ohjaaja1](https://github.com/outirantanen/ttos0100/wiki/Profiili-III)       

 <img src = "http://worldartsme.com/images/paper-mario-clipart-1.jpg" width ="200px"/> 


### Profiili4

[Ohjaaja2](https://github.com/outirantanen/ttos0100/wiki/Profiili-IV)     

 <img src = "http://www.pngmart.com/files/2/Luigi-PNG-Clipart.png" width ="200px"/> 
 

### Profiili5

[Tilaaja](https://github.com/outirantanen/ttos0100/wiki/Profiili-V)     

 <img src = "http://clipart-library.com/data_images/21050.jpg" width ="200px"/> 


### Profiili6

[Paha-Dude](https://github.com/outirantanen/ttos0100/wiki/Profiili-VI)    


 <img src = "http://worldartsme.com/images/deadpool-clipart-1.jpg" width ="200px"/> 


### Profiili7

[Viranomainen](https://github.com/outirantanen/ttos0100/wiki/Profiili-VII)


### Profiili8

Ylläpito..

### Profiili9

Organisaatio...

## Sidosryhmäkuva (Stakeholder map)

Sidosryhmään kuuluvat opiskelija, vertaisarvioija, kaksi ohjaajaa ( varsinainen ja tukiroolissa oleva), viranomainen, ylläpito, opinnäytetyön tilaaja sekä pahantahtoinen persoona x.

![](https://github.com/outirantanen/ttos0100/blob/master/kuvio.PNG)

## Asiakaspolku (Customer Journey)

Opiskelija valitsee opinnäytetyön aiheen, jonka jälkeen hänelle nimitetään kaksi ohjaajaa. Yrityksen /tilaajaorganisaation kanssa tehdään sopimukset ja opinnäytetyön toteutus voi alkaa. Opinnäytetyön kieliasu korjataan (korjauskehoitukset), jonka jälkeen opinnäytetyö testataan plagionnnin varalta. Jos opåinnäytetyö on valmis, se siirtyy arvosteltavaksi. Arvostelun jälkeen opinnäytetyö siirtyy julkiseen arkistoon, opinnäytetyölle voi tilata myös kannet. Opinnäytetyön kirjoittamisen jälkeen annetaan kypsyysnäyte. Kun kaikki vaiheet on suoritettu hyväksytysti, opiskelija valmistuu.

![](https://github.com/outirantanen/ttos0100/blob/master/karkea_polku.PNG)

### Touchpoint

![](https://github.com/outirantanen/ttos0100/blob/master/Na%CC%88ytto%CC%88kuva%202017-03-27%20kello%2021.50.53.png)

## Tuotteen yleisiä vaatimuksia ja rajoituksia (General Requirements and restrictions)

Tuotteen pitää täyttää ennenkaikkea tietoturvavaatimukset, mutta myös yleiset vaatimukset käytettävyyden, saatavuuden sekä luotettavuuden osalta. Järjestelmän pitää vastata sille asetettuja saatavuusvaatimuksia. 

Järjestelmään ei voi kirjautua sellainen taho, joka ei ole organisaation jäsen.


| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| GENREQ001 | Kirjautuminen | varmennus | Kuka vastaa | 
| GENREQ002 | Arvosanan syöttö | varmennus | Kuka vastaa | 
| GENREQ003 | Dokumentin salassapidettävä sisältö | varmennus | Kuka vastaa | 
| GENREQ004 | Järjestelmään ei saa yhteyttä | saavutettavuus | Kuka vastaa | 
| GENREQ005 | Tietokanta ei vastaa kyselyihin | eheys | Kuka vastaa | 



## Yleiset käyttötapaukset (General Use Cases)

Käyttötapaus I:  Tässä huomioituna käyttötapaus opiskelijan näkökulmasta. Opiskelija noudattaa opiskelijalle asetettua palvelupolkua.

### JÄRJESTELMÄÄN KIRJAUTUMINEN

Järjestelmään kirjautuessa syötetään organisaation sähköposti sekä esigeneroitu salasana. Kirjaumisen jälkeen salasana vaihdetaan. Salanan tulee olla vähintään 12 merkkiä pitkä, siinä tulee olla numeroita. Salasanaa ei tule luovuttaa muiden tietoon. 

Jos järjestelmä ei hyväksy salasanaa, otetaan yhteys ylläpitoon.

### HENKILÖTIETOJEN SYÖTTÄMINEN

Järjestelmässä on opiskelijan esitiedot tallennettuna, opiskelija tarkistaa onko ne oikein, jos niissä on virhe, opiskelijan on käytävä korjaamassa henkilötiedot ASIO - järjestelmään.

Opinnäytetyön ohjaaja tulee opiskelijan järjestelmänäkymään automatisoidusti järjestelmän kautta. Ohjaava opettaja ei välttämättä näy järjestelmässä heti opiskelijan luotua tunnukset. Se ei ole virhe, vaan ominaisuus.

Järjestelmään syötetään tilaajaorganisaation tiedot manuaalisesti. Opiskelijan on syötettävä tiedot kerralla oikein, sillä tilaajan tietoja voi opiskelija muokata vain kerran, jos sattuu tekemään kirjoitusvirheen. Kun opinnäytetyö on edennyt järjestelmässä tarpeeksi pitkälle, tilaajaorganisaation eikä opiskelija tietoja voi enää muokata, muuta kuin ylläpidion toimesta. Se ei ole järjestelmä virhe, vaan järjetelmän ominaisuus.

### TOTEUTUMINEN

Opiskelija täyttää järjestelmän kalenteriin aikataulun ja toteutuksen etenemisen, jota ohjaaja voi seurata.

![]( )


## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ001 | [Salasanan vaihtaminen](https://github.com/outirantanen/ttos0100/wiki/K%C3%A4ytt%C3%B6tapaus-I) | Kirjautuminen | Ode | 
| REQ002 | [Opinnäytetyön lataaminen järjestelmään](https://github.com/outirantanen/ttos0100/wiki/K%C3%A4ytt%C3%B6tapaus-II) | Järjestelmä | Ode | 
| REQ003 | Arvostelu numeerisesti ja kirjallisesti | Arvostelun toteuttaminen | Kuka vastaa | 
| REQ004 | järjestelmän tulee antaa sähköposti-ilmoitus uusista tapahtumista työtilassa. | Ilmoitukset | Ode |
| REQ005 | Järjestelmään pitää pystyä kirjautumaan, luomaan tunnukset sekä vaihtamaan salasanaa. | Kirjautuminen | Ode |
| REQ006 | Järjestelmään tulee pystyä syöttämään opinnäytetyön aihe, tilaaja, ohjaavat opettajat sekä alustavat päivämäärät. | Ode |
| REQ007 | Järjestelmään tulee pystyä syöttämään tilaajan tiedot. | Tilaaja | Ode |
| REQ008 | Järjestelmässä tulee voida tehdä sähköiset sopimukset opinnäytetyöstä. | Sopimukset | Ode |
| REQ009 | Järjestelmässä tulee voida seurata opinnäytetyönetenemistä, antaa palautetta opinnäytetyöstä, kysyä ohjaajalta tarvittaessa | Toimunnallisuus | Ode |
| REQ010 | Kaikki arvostelut tulee olla luettavissa järjestelmän kautta. | Toiminnallisuus | Ode |
| REQ011 | Järjestelmän tulee toimia JAMKin  tulostuspalvelun kanssa yhteen. | Tulostaminen | Ode |
| REQ012 | Järjestelmän tulee toimia useilla alustoilla VPN:n kanssa. | Toiminnallisuus | Ode |


## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ1 | Järjestelmän tulee kerätä kirjautumistietoja ja havaita poikkeavuuksia automatisoidusti. | Lokit | Ode|
| REQ2 | Käyttöliittymä on skaalautuva | Käyttöliittymä | Ode |
| REQ3 | Käyttöliittymä on esteetön | Käyttöliittymä | Ode |
| REQ4 | Palvelimen vasteaika pysyy alle 3s varmentamisessa | Suorituskyky | Ode |
| REQ5 | Järjestelmään jää varaus harkinnassa olevien laajennuksien toteutukselle (toiset kampukset) | Skaalautuvuus | Ode |
| REQ6 | Järjestelmä tukee alussa 2000 yhtäaikaista käyttäjää | Kapasiteetti | Ode |
| REQ7 | Talletetut opinnäytetyöt ovat haettavissa tämän järjestelmän kautta 2 vuotta | Luotettavuus | Ode |
| REQ8 | Järjestelmä testataan ja dokumentoidaan testaussuunnitelma mukaisesti | Testaus | Ode |
| REQ9 | Järjestelmän varmuuskopiot otetaan päivittäin | Luotettavuus | Ode |
 

### Suorituskyky (Performance)

Järjestelmän suorituskyvyn pitää kattaa alussa Jyväskylän ammattikorkeakoulun IT - instituutin opinnäytetyiden käsittely, alustava arvio kerralla "sisässä" olevista opinnäytetöistä on noin 200 opinnäytetyötä. Jolloin järjestelmän täytyy kestää noin 2000 kirjautunutta käyttäjää. Käynnistysvaiheen jälkeen järjestelmän tulee kestää Jyväskylän ammattikorkeakoulun kaikkia alojen opinnäytetyöt. Opiskelijoita on noin 8000, joista arviolta neljäsosa tekee opinnäytetyötä yhtäaikaisesti. Toisaalta järjestelmän odotetaan nopeuttavan arviointiprosessia, jolloin järjestelmän sisässä ei olisi yhtäaikaisesti niin monta opinnäytetyötä.

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00 | 400 yhtäaikaisesti kirjautunutta ohjaajaa (opettaja-tunnukset) | Suorituskyky | Kuka vastaa | 
| REQ01 | 2000 yhtäaikaisesti kirjaututta opiskelijaa (opiskelija- tunnukset) | Suorituskyky | Kuka vastaa | 
| REQ02 | 150 yhtäaikaista arviointitoimintoa | Suorituskyky | Kuka vastaa | 
| REQ03 | 1000 yhtäaikaisia kirjautumista VPN - yhteydellä | Suorituskyky | Kuka vastaa | 
| REQ04 | 200 yhtäaikaista kirjautumista ulkoverkosta (tilaajat) | Suorituskyky | Kuka vastaa | 

### Luotettavuus

Järjestelmä tulee rakentaa riittävän eheäksi kokonaisuudeksi, jotta tietoa ei häviä järjestelmästä. Järjestelmän tulee estää kirjautuminen ei toivotuilta kirjautumisyrityksiltä. Järjestelmän tulee tarvittaessa kyetä noutamaan jo kertaalleen arvioitu opinnäytetyö arkistosta, koska mahdollinen valitusprosessi voi olla vireillä.

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00 | Tietokannas RAID0+1 | Luotettavuus | Kuka vastaa | 
| REQ02 | Järjestelmän saavutettavuus asetetulla tasolla 95 % | Luotettavuus | Kuka vastaa | 
| REQ02 | Järjestelmä on suojattu palvelunestohyökkäyksiltä | Luotettavuus | Kuka vastaa | 
| REQ03 | Järjestelmän kirjautumisvaihetta ei pysty ohittamaan | Luotettavuus | Kuka vastaa | 


### Tietoturva

Järjestelmän tietoturvan tulee kattaa järjestelmä laaja-alaisesti. Tietoturvan osalta testaukset tulee tehdä riittävän kattavan kattavasti, jotta järjestelmän eheys, saavutettavuus ja luotettavuus toteutuu halutulla tasolla. Järjestelmän tietoturva testaus tullaan testaamn säännöllisesti, järjestestelmän tietoturvaa testataan myös sovelluskehityksen määrätyissä vaiheissa. Kaikissa tietoturvatestauksissa noudatetaan annettua testaussuunnitelmaa. Kaikki havaitut pokeamat raportoidaan testaussuunnitelmassa sovitulla tavalla. 

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00 | Sisäänkirjautumistavaihetta ei pysty ohittamaan | Tietoturva | Kuka vastaa | 
| REQ01 | Salasana tulee päivittää ensimmäisen sisäänkirjautumisen yhteydessä | Tietoturva | Kuka vastaa | 
| REQ02 | Tietokannat sijoitetaan omille palvelimilleen | Tietoturva | Kuka vastaa | 
| REQ03 | Tietokantapalvelimella käytössä välimuisti, johon oma rajapinta | Tietoturva | Kuka vastaa | 
| REQ04 | Tietokantaan ei pysty kirjautumaan kuin paikallisesti | Tietoturva | Kuka vastaa | 
| REQ05 | Palvelimien verkkoliikenteen määrää seurataan automatisoidusti | Tietoturva | Kuka vastaa | 
| REQ06 | Järjestelmä tunnistaa asetetut poikkeavuudet automatisoidusti | Tietoturva | Kuka vastaa | 
| REQ07 | Sallitaan ainostaan HTTPS - yhteydet | Tietoturva | Kuka vastaa | 

### Käytettävyys

Järjestelmän käyttöliittymä tulee yksinkertaiseksi ja helpoksi käyttää, käyttöliittymässä huomioidaan esteetömyysnäkökulmat. Käyttöliittymän suunnittelussa noudatetaan standardeja sekä suosituksia, käyttöliittymä rakennetaan hyväksihavaittujen käytäntöjen mukaisesti. Sivusto on skaalautuva, kykyaikainen ja kevyt.

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00 | Esteettömyys | Käytettävyys | Kuka vastaa | 
| REQ01 | Skaalautuvuus | Käytettävyys | Kuka vastaa | 
| REQ002 | Standardit | Käytettävyys | Kuka vastaa | 
| REQ003 | Saavutettavuus | Käytettävyys | Kuka vastaa | 
| REQ004 | Kohtuuliset latausajat | Käytettävyys | Kuka vastaa | 


## Palvelun prototyyppi


Prototyypissä kirjaumisikkuna ja alustava luonnos sisältönäkymästä.

[Linkki Prototyyppiin](https://www.fluidui.com/editor/live/preview/p_EPCgBALJlfZJKhl5tbBRkq9GTTqk6Pv4.1487257549446)

![](https://github.com/outirantanen/ttos0100/blob/master/kirjautuminen.PNG)


## Tärkeimmät tunnistetut ominaisuudet (Features)

Tärkeimpiä ominaisuuksia ovat sisäänkirjautuminen, uuden opinnäytetyön lisääminen järjestelmään sekä opinnäytetöiden arviointi. Ylläpidon kannalta tärkeitä ominaisuuksia ovat tapahtumien seuraaminen, logitietojen listautuminen sekä järjestelmän eheys.

| Ominaisuus | Prioriteetti | Muuta |
| :-: | :-: | :-: |
| [Kirjautuminen](https://github.com/outirantanen/ttos0100/wiki/Ominaisuus:-kirjautuminen) | Tärkeä | Ensimmäinen kirjautuminen järjestelmään |
| [Aiheen syöttäminen]() | | |
| [Tilaajan tiedot ja lyhyt kuvaus yrityksestä]() | | |
| [Opinnäytetyön lataaminen järjestelmään](https://github.com/outirantanen/ttos0100/wiki/Ominaisuus:-opn-j%C3%A4rjestelm%C3%A4%C3%A4n) | Tärkeä | Opinnäytetyön katselmus |
| [itse arviointi]() | | |
| [Arviointikriteerit]() | | |
| [Tapahtumien seuraaminen](https://github.com/outirantanen/ttos0100/wiki/Ominaisuus:-Tapahtumat) | Tärkeä | Ylläpito |



## Julkaisun suunnitelma

| Aika + Ominaisuuus | Kuvaus | Vastuu | Prioriteetti |
|:-:|:-:|:-:|:-:|
| 1.1.2010 [Kirjautuminen](https://github.com/outirantanen/ttos0100/wiki/Ominaisuus:-kirjautuminen)| Järjestelmään kirjautuminen | Ode | Tärkeä |
| 1.4.2011 [Opinnäytetyö lisäys](https://github.com/outirantanen/ttos0100/wiki/Ominaisuus:-opn-j%C3%A4rjestelm%C3%A4%C3%A4n) | Opinnäyteyön lataaminen järjestelmään | Ode | Tärkeä |
| 15.4.2016 [Lokit](https://github.com/outirantanen/ttos0100/wiki/Ominaisuus:-Tapahtumat) | järjestelmän tapahtumatiedot/seuranta | Ode | Tärkeä |


# Palvelun/ohjelmiston arkkitehtuuri 

### Suuntaa-antava kuvaus :D (Deployment diagram )

![](https://github.com/outirantanen/ttos0100/blob/master/arkkitehtuuri.PNG)


# Arkkitehtuuriin/teknologiaan liityvät vaatimukset

### Ylläpito (Maintenance)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ001 | Varmuuskopiointi | Yllläpito | Ode | 
| REQ002 | Eheys | Tekninen | Ode | 
| REQ003 | Latausajat | Käytettävyys | Ode | 
| REQ004 | Saavutettavuus | Käytettävyys | Ode | 

### Yleinen tietokantakuvaus (Database ER-diagram)

ER-kaavio

![](https://github.com/outirantanen/ttos0100/blob/master/pika-er.PNG)


# Testauksen vaatimukset (Testing requirements)

### Testattavuus

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
|  [REQID10202: 0](https://github.com/outirantanen/ttos0100/wiki/Testaus:-Kirjautumisprosessi)   | Sisäänkirjautuminen oikeilla tunnuksilla | Kirjautuminen: tunnukset | Ode | 
|[REQID10202: 1-2](https://github.com/outirantanen/ttos0100/wiki/Testaus:-Kirjautumisprosessi) | Sissäänkirjautuminen virheellisillä tunnuksilla | Kirjautuminen: tunnukset | Ode | 
| [REQID10202: 11](https://github.com/outirantanen/ttos0100/wiki/Testaus:-Kirjautumisprosessi) | Kirjautumiseen kuluva aika | Kirjautuminen: vasteaika | Ode | 
| [REQID10202: 7](https://github.com/outirantanen/ttos0100/wiki/Testaus:-Kirjautumisprosessi) | Kirjautumiskenttiin kopioiminen | Kirjautuminen: Copy/Paste | Ode | 
| [REQID10202: 4](https://github.com/outirantanen/ttos0100/wiki/Testaus:-Kirjautumisprosessi) | Kirjautumiskentät ovat tyhjät | Kirjautuminen: blank | Ode | 



### Tunnistetut riskit ja testikohteet
```
  Riski -> Testaustarve
  Vaatimus -> Testaustarve
```


### Dokumentit, standardit ja lähteet


*Lähteet*

| ID | Lähde | Kuvaus | Linkki | 
|:-:|:-:|:-:|:-:| 
| Id0 | Wikipedia | Vaatimusmäärittely |   https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely
- | 
| - | -  | - | 
| - | -  | - | 
| - | -  | - | 






