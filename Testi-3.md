### Testitapaus ID  : 3

  * Testitapauksen suunnittelija: Matias Falkenberg
  * Testitapauksen hyväksyjä: -
  * Luontipvm : 28.3.2017

### Päivityshistoria

Versio 1 - 28.3.2017 testitapaus luotu

### Testin kuvaus

Oppilas pystyy muuttamaan vertaisarvostelijan tietoja, vertaisen vaihtuessa.

### Testin tavoite

Oppilas pystyy onnistuneesti vaihtamaan tietoja, jos esim. vertaiselle käy jotain, eikä voi enää osallistua arvosteluun.

### Lähde testille.

Jos joutuu vaihtamaan vertaisarvostelijan tietoja, jos ei vertainen voi enää osallistua jostain syystä.

* TV10 - Opiskelija pystyy muuttamaan vertaisen tietoja.

### Alkutilanne (Pre-state): 

* Muokattavat tiedot järjestelmässä.

### Testiaskeleet (Test Steps)

* Aloitus tiedot poistetaan, varmistetaan että poituneet.
* Asetetaan uudet tiedot ja tallennetaan.
* Varmistetaan, että tallentuneet ja vaihtuneet.

### Huomioitava testin aikana

* Kestääkö tiedoissa kuinka kauan päivittyä?

### Testin lopputilanne (End-State)

* Vanhat tiedot vaihtuvat uusiin.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

Pass: Tiedot vaihtuvat onnistuneesti. Vanhat poistuvat, uudet tulevat tilalle.

Fail: Tiedot eivät poistu, muutu tai tallennu.
