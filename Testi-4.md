### Testitapaus ID  : 4

  * Testitapauksen suunnittelija: Matias Falkenberg
  * Testitapauksen hyväksyjä: -
  * Luontipvm : 28.3.2017

### Päivityshistoria

Versio 1 - 28.3.2017 testitapaus luotu

### Testin kuvaus

Poistaa opinnäytetyö järjestelmästä.

### Testin tavoite

Onnistuuko poistaminen esim. opiskelijalta.

### Lähde testille.

Jos työn jollekin versiolle esimerkiksi ei ole enää käyttöä ja se pitäisi poistaa.

* TV6 - Työ pitää pystyä poistamaan järjestelmästä tarvittaessa.

### Alkutilanne (Pre-state): 

Testi-dokumentti järjestelmässä.

### Testiaskeleet (Test Steps)

* Poistetaan työ järjestelmästä.
* Kirjaudutaan ulos ja sisään.
* Ladataan uusi ja katsotaan näkyykö uusi paikallaan.

### Huomioitava testin aikana

Toimiiko poistamis toiminto odotetusti. Aiheuttaako minkäänlaista kuormitusta.

### Testin lopputilanne (End-State)

Vanha poistettu, uusi tilalla.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

Pass: Vanha on saatu poistettua ja uusi saatu tilalle.

Fail: Vanha ei ole poistunut, uusi ei ole paikalla.
