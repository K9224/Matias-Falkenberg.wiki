### Testitapaus ID  : 1

  * Testitapauksen suunnittelija: Matias Falkenberg
  * Testitapauksen hyväksyjä: -
  * Luontipvm : 28.3.2017

### Päivityshistoria

Versio 1 - 28.3.2017 testitapaus luotu

### Testin kuvaus

Testataan kuinka montaa samanaikaista sisäänkirjausta järjestelmä kestää.

### Testin tavoite

Estettyä ruuhkautuminen.

### Lähde testille.

Järestelmässä voi olla monta samainaikaista käyttäjää.

* Suorituskyky.

## Alkutilanne (Pre-state)

Ilman minkäänlaista liikennettä ja erillisessä verkossa, poissa julkisesta käytöstä.

## Testiaskeleet.

* Ruvetaan kirjauttamaan esim. botteja järjestelmään tietty määrä.

* Nostetaan määrää niin kauan kunnes tukkeutuu.

## Huomioitava testin aikana.

Kuinka moni kirjautuminen epäonnistuu.

## Testinlopputilanne (End-state)

Missä vaiheessa palvelu on täysin tukkoutunut.

## Testin "tuomio"/tulos (Pass/Fail Criteria):

Pass: Sisään kirjautuneiden määrä on saavutettu määrä, ja järjestelmä toimii moitteettomasti ruuhkasta huolimatta

Fail: Järjestelmä tukkoutuu vähemmästä määrästä, kun tarkoitus olisi samaan aikaan saada kirjattua sisään henkilöitä.