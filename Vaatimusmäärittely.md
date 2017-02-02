# Vaatimusmäärittely


## Sisällysluettelo

* [Asiakastarina]()
* [Sidosryhmät ja profiilikuvaukset]()
* [Sidosryhmäkuva]()
* [Asiakaspolku]()
* [Yleinen käyttötapaus]()
* [Yleiset toiminnalliset vaatimukset]()
* [Yleiset ei-toiminnalliset vaatimukset]()
* [Palvelu MockUp]()
* [Tärkeimmät ominaisuudet]()
* [Julkaisun suunnitelma]()
* [Palvelun/ohjelmiston arkkitehtuuri]()
* [Testaus ja laadunvarmistus]()
* [Lähteet]()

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

Suomalainen korkeakouluopiskelija aloittaa opintonsa kekimäärin 20 - vuotiaana, mutta korkeakouluopiskelijoiden keski-ikä on 25 - vuotta. Opiskelija on siis noin 25 - vuotias, osa-aikatyössä käyvä nainen, it - alan opiskelja on mies, ilman osa-aika työtä. Voisi arvella uuden opintotukiuudistuksen lisäävään opiskelijoiden halua valmistua hyvissäajoin. Toisaalta opintolainan kasvatus saattaa lisätä myös osa-aika työskentelyn määrrää ja näin ollen pitkittää valmistumista.

###Profiili1

![](http://free.clipartof.com/150/176-Free-Cartoon-Owl-Clipart.jpg)
Opiskelija on 24 - vuotias neljännen vuoden opiskelija Jyväskylän ammattikorkeakoulussa. Opiskelija on mies, asuu Jyväskylän keskustassa ja on saanut työpaikan opinnäytetyön tilaajalta. Opiskelijalla on kiire saada opinnäytetyö arvosteltavaksi ennen kesäkuun viimeistä arviointia. Opiskelijan tavoite opinnäytetyöstä on H3, koska ei ehdi panostaa opinnäytetyöhön enempää. Opiskelija on kotoisin Oulusta, jossa myös uusi työpaikka odottaa VTT:n kyberturvallisuuskeskuksessa. Opiskelija2:n poikaystävä asuu Oulussa, he menivät viime syksynä kihloihin.

###Profiili2
![](http://downloadclipart.org/do-upload/clipart/2016-03/Cartoon_Penguin_clip_art.jpg)
Opiskelija on 36- vuotias nainen Jyväskylästä. Hänen suuntautumisensa on kyberturvallisuus. Opiskelija asuu Jyväskylässä. Opiskelija opiskelee iltaryhmässä, joten hänellä ei ole mahdollisuutta minkäänlaiseen normaaliin sosiaalisen elämään, ennenkuin hän on valmistunut. Opiskelija tavoittelee opinnäytetyöstä kiitettävää arvosaa, mutta ennenkuin hän pääsee tekemään opinnäytetyötä, hänen pitää löytää harjoittelupaikka ja opinnäytetyön aihe.Opiskelija on neljännen vuoden opiskelija, mutta ongelmaksi on muodostunut, että kyberturvallisuuden alan työpaikat toivovat ylempää AMK - tutkintoa ja sitähän tämä ei ole. Koska työ- tai harjoittelupaikka ei ole löytynyt, opiskelijalla on suuria motivaatio-ongelmia. Opiskelijalla on 4- vuotias lapsi, ja mies joka on töissä Paperitehtaalla.

###Profiili3
  
![](http://worldartsme.com/images/paper-mario-clipart-1.jpg)
  
Ohjaaja1 omaa pitkän työhistorian alalta, silloin kun hän on opiskellut insinööritutkintoa, työpaikan löysi vain kysymällä, insinööritutkinto oli arvostettu ja kunnioitettu tutkinto. Töihin pääsi jo ensimmäisen opiskeluvuoden jälkeen. Ohjaaja1:llä on vastuulla lukukausittain noin 150 opiskelijaa, ohjaaja1 kokee, että hänellä ei riitä enää aika keskittyä opettamiseen, eikä kurssisuoritusten arviointiin. Kaikki aika menee opetustuloksia kirjatessa ja tuntiseurantakaavakkeita täyttäessä. 

Koska ohjaaja1 kokee niin suurta stressiä ja painetta, hän kokee uuden opinnäytetyön koneellisen arvostelujärjestelmän helpottavan työtä. Ohjaaja1 toivoo, että opettaja saisi välillä myös valita omat ohjattavansa, eikä niitä aina vaan määrättäisi, koska sujuva yhteistyö opiskelijan kanssa lisää molempien työn miellekkyyttä. Ja onhan mielenkiintoisempaa osallistua opinnäytetyön ohjaamiseen, joka itseäkin kiinnostaa.

###Profiili4
  
![](http://www.pngmart.com/files/2/Luigi-PNG-Clipart.png)
  
Ohjaaja2:lla on kolme teini-ikäistä lasta. Ohjaaja2:n äidillä on juuri diaknosoitu Alzheimerin tauti, Ohjaaja2 toivoo voivansa viettää enemmän aikaa perheen kanssa, mutta koska iltaryhmiä koulussa on nykyään niin paljon, hän ehtii harvoin alkuillasta kotiin perheen luo. Työelämän ja perhe-elämän yhteensovittaminen on nykyisten työelämävaatimusten kanssa niin hankalaa. Salillekaan ei enää ehdi, kuin päivisin ennen työn alkua ja silloin sali on todella ahdas ja laitteet varattuja.

Ohjaaja2 on helpottunut, koska häntä ei valittu opinnäytetyön varsinaiseksi ohjaajaksi, aika on muutenkin kortilla ja sitten pitää vielä korjailla opiskelijoiden tyylittelyvirheitä raportti-pohjassa. Eikö ne nyt vielä kolmen vuoden jälkeen ole oppineet kirjoitusohjelmaa käyttämään.

###Profiili5
  
![](http://clipart-library.com/data_images/21050.jpg)
  
Opinnäytetyön tilaaja on innostunut opinnäytetyöstä, sekä opiskelijan tuomista uusista näkemyksistä. Tilaaja on kiireinen pk-yrityksen toimitusjohtaja, jolla vaimo ja kaksi lasta. Heillä on myös 5- vuotias boxeri, jonka kanssa koko perhe harrastaaa aktiivisesti. Tilaajaa ei kiinnosta paperisten kaavakkeiden täyttö, miksi asioita ei voida hoitaa sähköisesti. "Aika on rahaa ja raha on ansaittava" on tämän Tilaajan motto.

###Profiili6

![](http://worldartsme.com/images/deadpool-clipart-1.jpg)

Paha-Dude voi aiheuttaa prosessille pahoja uskottavuusongelmia, jos tietoturvasta ei ole huolehdittu.

Paha-Dude murtautuu järjestelmiin, koska hän voi. Häntä ei kiinnosta yhteiskunnan moraalisäännöt, koska hän on niiden yläpuolella. Paha-Dude ei myöskään jaksa lähteä istumaan koulupenkille neljäksi vuodeksi, koska Paha-Dude kokee tietotaitonsa olevan korkeammalla kuin kenenkään muun. Paha-Dude nauttii, kun pääsee järjestelmiin sisälle tekemään tuhoja. Pahan-Duden päämäärä on muokata opinnäytetöiden sisältöjä ja mahdollisesti päästä näkemään salassapidettävää tutkimustulosta ja kiristää sillä kaikkia, tai ainakin myydä se tieto pillkahintaan, jotta saa ostettua uuden näytönohjaimen..

Paha-Dude on ainakin median ja useimpien muidenkin oletuksien mukaan huppupäinen teinipoika, joka on ympäröity mustilla ja vihreillä valoilla ja ilmassa leijuu nollia ja ykkösiä. Rohkeimmat uskaltavat kuitenkin epäillä, että Paha-Dude näyttää keskiverto kansalaiselta, käy töissä ja hänellä on ystäviä ja perhe. Koripallon sijaan Paha-Dude on valinnut pelikentäksi ohjelmistot ja verkot, ja on omassa lajissaan suvereeni.

Toisin kuin yleisesti oletetaan, Paha-Dude ei murtaudu verkkoon öisin, vaan seuraa milloin verkko on aktiivisimillaan ja piiloutuu muun verkkoliikenteen avulla. Paha-Dude myös laskee, milloin verkkoa ei todennäköisimmin ajeta alas pienistä poikkeavuuksista huolimatta.

###Profiili7

Virainomainen valvoo ja velvottaa ammattikorkeakoulua noudattaamaan esimerkiksi seuraavia lakeja:

- Asetus korkeakoulututkintojen järjestämisestä
- Ammattikorkeakoululaki
- Valtioneuvoston asetus ammattikorkeakouluista
- Laki opiskelijavalintarekisteristä, korkeakoulujen valtakunnallisesta tietovarannosta ja ylioppilastutkintorekisteristä 
- Henkilötietolaki, - asetus
- Laki yhdenvertaisuudesta
- Työsuojelulaki
- Salassapito
- EU - lainsääntö (Sosiaali- ja terveysala)
- Tietosuoja
- Tekijänoikeudet
.....

###Profiili8

Ylläpito..

###Profiili9

Organisaatio...

## Sidosryhmäkuva (Stakeholder map)

Sidosryhmään kuuluvat opiskelija, vertaisarvioija, kaksi ohjaajaa ( varsinainen ja tukiroolissa oleva), viranomainen, ylläpito, opinnäytetyön tilaaja sekä pahantahtoinen persoona x.

![](https://github.com/outirantanen/ttos0100/blob/master/kuvio.PNG)

## Asiakaspolku (Customer Journey)

Opiskelija valitsee opinnäytetyön aiheen, jonka jälkeen hänelle nimitetään kaksi ohjaajaa. Yrityksen /tilaajaorganisaation kanssa tehdään sopimukset ja opinnäytetyön toteutus voi alkaa. Opinnäytetyön kieliasu korjataan (korjauskehoitukset), jonka jälkeen opinnäytetyö testataan plagionnnin varalta. Jos opåinnäytetyö on valmis, se siirtyy arvosteltavaksi. Arvostelun jälkeen opinnäytetyö siirtyy julkiseen arkistoon, opinnäytetyölle voi tilata myös kannet. Opinnäytetyön kirjoittamisen jälkeen annetaan kypsyysnäyte. Kun kaikki vaiheet on suoritettu hyväksytysti, opiskelija valmistuu.

![](https://github.com/outirantanen/ttos0100/blob/master/karkea_polku.PNG)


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

###TOTEUTUMINEN

Opiskelija täyttää järjestelmän kalenteriin aikataulun ja toteutuksen etenemisen, jota ohjaaja voi seurata.

![]( )


## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)

- järjestelmän tulee antaa sähköposti-ilmoitus uusista tapahtumista työtilassa (ilmoitukset)
- Järjestelmään pitää pystyä kirjautumaan, luomaan tunnukset sekä vaihtamaan salasanaa. 
- Järjestelmään tulee pystyä syöttämään opinnäytetyön aihe, tilaaja, ohjaavat opettajat sekä alustavat päivämäärät
- Järjestelmään tulee pystyä syöttämään tilaajan tiedot: organisaatio, etunimi, sukunimi, sähköpostiosoite, yrityksen osoitetiedot, puhelinnumero, vastuuhenkilö..
- Järjestelmässä tulee voida tehdä sähköiset sopimukset opinnäytetyöstä
- järjestelmässä tulee voida seurata opinnäytetyönetenemistä, antaa palautetta opinnäytetyöstä, kysyä ohjaajalta tarvittaessa
- kaikki arvostelut tulee olla luettavissa järjestelmän kautta.
 
| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ001 | Henkilötietojen täyttäminen | kirjatuminen | Kuka vastaa | 
| REQ002 | Tilaajan tietojen täyttäminen | Sopimus | Kuka vastaa | 
| REQ005 | Arvostelu numeerisesti ja kirjallisesti | Arvostelun toteuttaminen | Kuka vastaa | 


## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)

- Järjestelmän tulee toimia JAMKin  tulostuspalvelun kanssa yhteen
- järjestelmän tulee kerätä kirjautumistietoja ja havaita poikkeavuuksia automatisoidusti
- järjestelmän pitää toimia mobiililaiteilla
- järjestelmän tulee toimia useilla alustoilla, myös MACilla, myös VPN:n kanssa MACilla
- Järjestelmän tulee tukea useita eri kieliä

### Suorituskyky? (Performance)

qui dolorem ipsum quia dolor sit amet, consectetur, adipisci velit, sed quia non numquam eius modi tempora 
incidunt ut labore et dolore magnam aliquam quaerat voluptatem. Ut enim ad minima veniam, 
quis nostrum exercitationem ullam corporis suscipit laboriosam, nisi ut aliquid ex ea commodi consequatur?

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Suorituskyky | Kuka vastaa | 
| REQ00x | Vaatimus? | Suorituskyky | Kuka vastaa | 
| REQ00x | Vaatimus? | Suorituskyky | Kuka vastaa | 

### Luotettavuus?

qui dolorem ipsum quia dolor sit amet, consectetur, adipisci velit, sed quia non numquam eius modi tempora 
incidunt ut labore et dolore magnam aliquam quaerat voluptatem. Ut enim ad minima veniam, 
quis nostrum exercitationem ullam corporis suscipit laboriosam, nisi ut aliquid ex ea commodi consequatur?

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Luotettavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Luotettavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Luotettavuus | Kuka vastaa | 


### Tietoturva?

qui dolorem ipsum quia dolor sit amet, consectetur, adipisci velit, sed quia non numquam eius modi tempora 
incidunt ut labore et dolore magnam aliquam quaerat voluptatem. Ut enim ad minima veniam, 
quis nostrum exercitationem ullam corporis suscipit laboriosam, nisi ut aliquid ex ea commodi consequatur?

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 

### Käytettävyys

qui dolorem ipsum quia dolor sit amet, consectetur, adipisci velit, sed quia non numquam eius modi tempora 
incidunt ut labore et dolore magnam aliquam quaerat voluptatem. Ut enim ad minima veniam, 
quis nostrum exercitationem ullam corporis suscipit laboriosam, nisi ut aliquid ex ea commodi consequatur?

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 


## Palvelu MockUp-prototyyppi


qui dolorem ipsum quia dolor sit amet, consectetur, adipisci velit, sed quia non numquam eius modi tempora 
incidunt ut labore et dolore magnam aliquam quaerat voluptatem. Ut enim ad minima veniam, 
quis nostrum exercitationem ullam corporis suscipit laboriosam, nisi ut aliquid ex ea commodi consequatur?

![](https://github.com/outirantanen/ttos0100/blob/master/mc_up.PNG)

![](https://github.com/outirantanen/ttos0100/blob/master/mc_up_2.PNG)


## Tärkeimmät tunnistetut ominaisuudet (Features)

qui dolorem ipsum quia dolor sit amet, consectetur, adipisci velit, sed quia non numquam eius modi tempora 
incidunt ut labore et dolore magnam aliquam quaerat voluptatem. Ut enim ad minima veniam, 
quis nostrum exercitationem ullam corporis suscipit laboriosam, nisi ut aliquid ex ea commodi consequatur?

| Ominaisuus | Prioriteetti | Muuta |
| :-: | :-: | :-: |
| [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 5](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 6](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 7](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |



## Julkaisun suunnitelma

| Aika + Ominaisuuus | Kuvaus | Vastuu | Prioriteetti |
|:-:|:-:|:-:|:-:|
| 1.1.201x [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 1.4.201x [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 15.4.201x [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 5.5.201x [Ominaisuus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |


# Palvelun/ohjelmiston arkkitehtuuri 

### Yleinen sijoittelunäkymä (Deployment diagram )

![](https://openclipart.org/image/800px/svg_to_png/17266/berteh-flow-diagram-symbols.png&disposition=attachment)


# Arkkitehtuuriin/teknologiaan liityvät vaatimukset

### Ylläpito (Maintenance)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Yllläpito | Kuka vastaa | 
| REQ00x | Vaatimus? | Tekninen | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 

### Yleinen tietokantakuvaus (Database ER-diagram)

ER-kaavio

![](https://openclipart.org/image/800px/svg_to_png/17266/berteh-flow-diagram-symbols.png&disposition=attachment)


# Testauksen vaatimukset (Testing requirements)

### Testattavuus

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 



# Tunnistetut riskit ja testikohteet

  * Riski -> Testaustarve
  * Vaatimus -> Testaustarve



### Dokumentit, standardit ja lähteet

qui dolorem ipsum quia dolor sit amet, consectetur, adipisci velit, sed quia non numquam eius modi tempora 
incidunt ut labore et dolore magnam aliquam quaerat voluptatem. Ut enim ad minima veniam, 
quis nostrum exercitationem ullam corporis suscipit laboriosam, nisi ut aliquid ex ea commodi consequatur?


*Lähteet*

| ID | Lähde | Kuvaus | Linkki | 
|:-:|:-:|:-:|:-:| 
| Id0 | Wikipedia | Vaatimusmäärittely |   https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely
- | 
| - | -  | - | 
| - | -  | - | 
| - | -  | - | 






