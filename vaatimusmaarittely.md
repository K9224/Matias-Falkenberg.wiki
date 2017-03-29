# Vaatimusmäärittely


## Sisällysluettelo

* [Asiakastarina](#asiakastarina)
* [Sidosryhmät ja profiilikuvaukset](#sidosryhmät-stakeholders-ja-profiilikuvaukset-profile-descriptions)
* [Sidosryhmäkuva](#sidosryhmäkuva-stakeholder-map)
* [Asiakaspolku](#asiakaspolku-customer-journey)
* [Yleinen käyttötapaus](#yleiset-käyttötapaukset-general-use-cases)
* [Yleiset toiminnalliset vaatimukset](#palveluun-liittyvät-toiminnalliset-vaatimukset-functional-requirements)
* [Yleiset ei-toiminnalliset vaatimukset](#palveluun-liittyvät-ei-toiminnalliset-vaatimukset-non-functional-requirements)
* [Palvelu MockUp](#palvelu-mockup-prototyyppi)
* [Tärkeimmät ominaisuudet](#tärkeimmät-tunnistetut-ominaisuudet-features)
* [Testaus ja laadunvarmistus](#testauksen-vaatimukset-testing-requirements)
* [Lähteet](#lähteet)

## Johdatus

Tilaaja (Karo Saharinen)on tilannut vaatimusmäärittelyn opinnäytetyön arviointi prosessia varten olevaan ohjelmaan.


### Palvelukuvaus

Tilaaja on pyytänyt automatisoidun opinnäytetön tarkastukseen olevan työkalun. 

### Vaatimusmäärittelytyön tilaaja

Kyberturvallisuuslinjan koulutusvastaava Karo Saharinen.

### Vaatimusmäärittelyn toimittaja

Matias Falkenberg K9224.

## Asiakastarina

Eemeli Cunttunen, opiskelija, on Tehnyt opinnäytetyönsä ja palauttaa työnsä sovellukseen. Palautteeksi tulee hieman korjattavaa ja Eemeli korjaa sovelluksessa olevien kommenttien ja parhaan tietämyksensä mukaan. Opinnnäytetyö läpi. Helppopelppo.

## Sidosryhmät (Stakeholders) ja profiilikuvaukset (Profile descriptions)

[Profiilikuvaukset](Asiakasprofiilit)

## Sidosryhmäkuva (Stakeholder map)

![](http://i.imgur.com/hrCWH3l.png)

## Asiakaspolku (Customer Journey)

![](http://i.imgur.com/RJ9v6Rs.png)



## Yleiset käyttötapaukset (General Use Cases)

[General use case 1](Use-case-1)
![](http://i.imgur.com/jNMm4uT.png)


***


[General use case 2](Use-case-2)
![](http://i.imgur.com/RrBwiyM.png)

## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)

| ID | |
|:-:|:-:|
| TV1 | Palvelu hyödyntää Jamk:in tunnuksia. |
| TV2 | Tallennus mahdollisuus myöhempää jatkamista varten. |
| TV3 | Tulee ilmoittaa, jos tarkastusta ei tule tietyssä ajassa, ettei työ jää roikkumaan |
| TV4 | Opiskelijan tulee antaa opinnäytetyön tilaajan tiedot |
| TV5 | Opiskelijan tulee antaa vertaisarvioijan tiedot. |
| TV6 | Koulutusvastaava pystyy muokkaamaan arvioiden ja vertaisarvijoijan tietoja, jos eivät jostain syystä kykenekkään osallistumaan. |
| TV6 | Työ pitää pystyä poistamaan järjestelmästä tarvittaessa. |
| TV7 | Työ täytyy pystyä lukemaan järjestelmästä ilman lataamista. |
| TV8 | Sovelluksen tulee hyväksyä opiskelijoilta tiedostoina vain dokumentteja. |
| TV9 | Arvosanojen keskiarvo kahden desimaalin tarkkuudella. |
| TV10 | Opiskelija pystyy muuttamaan vertaisen tietoja. |

## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)
| ID | |
|:-:|:-:|
| ETV1 | Täytyy toimia kaikilla selaimilla. |
| ETV2 | Täytyy toimia Jamkin verkon ulkopuolella. |
| ETV3 | Täytyy päästä Jamkin tietokantaan. |
| ETV4 | Ilmoittaa osallisille muutoksista, esim. sähköpostitse. |
| ETV5 | Täytyy pystyä vaihtamaan kieltä. |

### Suorituskyky? (Performance)
| ID | |
|:-:|:-:|
| PRF1 | Toimittava hyvin myös huonommilla alustoilla. |
| PRF2 | Toimittava ilman suurempia viiveitä. |

### Luotettavuus?
| ID | |
|:-:|:-:|
| RLB1 | Täytyy toimia monen käyttäjän samanaikaisen käytön aikana. |
| RLB2 | Toimittava jatkuvasti, kellon ympäri. |
| RLB3 | Varmuuskopiointi säännöllisin väliajoin.|

### Tietoturva?
| ID | |
|:-:|:-:|
| SEC1 | Salattuyhteys. |
| SEC2 | Tiedostot tarkistettava haittaohjelmilta. |
| SEC3 | Osallisten tietojen muokkaaminen vain Jamkin verkossa. |
| SEC4 | Kaksivaiheinen todennus. |

### Käytettävyys
| ID | |
|:-:|:-:|
| USG | Käyttöliittymä selkeä ja helppokäyttöinen. |

## Palvelu MockUp-prototyyppi

[MockUp-prototyyppi](https://www.fluidui.com/editor/live/preview/p_ZmqygFATfdATWQewFsxkhcn3Kx7sQyru)

### Touchpoint

![](http://i.imgur.com/g8yVEDd.png)

## Tärkeimmät tunnistetut ominaisuudet (Features)


| Ominaisuus |
| :-: |
| [Ominaisuus 1](Ominaisuus-1) |
| [Ominaisuus 2](Ominaisuus-2) |
| [Ominaisuus 3](Ominaisuus-3) |


# Testauksen vaatimukset (Testing requirements)

### Testattavuus

| Id | Vaatimuksen kuvaus | kategoria |
|:-:|:-:|:-:|
| PRF1 | [Ruuhkanhallinta](Testi-1) | Suorituskyky |
| FR1 | [Kuittaus](Testi-2) | Toiminnallinen vaatimus |
| FR2 | [Opiskelija muuttaa tietoja](Testi-3) | Toiminnallinen vaatimus |
| FR3 | [opinnäytetyön poisto](Testi-4) | Toiminnallinen vaatimus |
| NFR1 | [Selaimet](Testi-5) | Ei toiminnalliset vaatimukset |



### *Lähteet*

| ID | Lähde | Kuvaus | Linkki | 
|:-:|:-:|:-:|:-:| 
| Id0 | Wikipedia | Vaatimusmäärittely |   https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely |