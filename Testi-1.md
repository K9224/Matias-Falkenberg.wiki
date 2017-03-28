### Testitapaus ID  : TCID1234

  * Testitapauksen suunnittelija: Matias Falkenberg
  * Testitapauksen hyväksyjä: -
  * Luontipvm : 28.3.2017

### Testin kuvaus

Testataan kuinka montaa samanaikaista sisäänkirjausta järjestelmä kestää.

### Testin tavoite

Saada ruuhkanhallinta toimivaksi.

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