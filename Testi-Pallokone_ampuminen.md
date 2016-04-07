### Testitapaus ID  : Pallokone ampuminen

  * Testitapauksen suunnittelija: Veeti
  * Testitapauksen hyväksyjä: Hyväskyjä
  * Luontipvm : 24.03.2016

### Päivityshistoria

* versio 0.1 - 24.03.2016 - Hyväksyjä - testitapaus hyväksytty
* versio 0.1 - 24.03.2016 - Veeti - testitapaus luotu

### Testin kuvaus

Tutkitaan lentääkö pallo ampuessa.

### Testin tavoite

Pallon tulisi lähteä koneesta

### Alkutilanne (Pre-state): 

Pallokone on valmiustilassa.

### Testiaskeleet (Test Steps)

1. Pallokone on valmiustilassa
2. Kone vastaanottaa ampumis kutsun
3. Kone tutkii onko koneessa palloja
4. Koneen palloa heittävät moottorit käynnistyvät
5. Kone syöttää yhden pallon moottoreille
6. Pallo lentää koneesta
7. Kone odottaa uutta ampumis kutsua tietyn ajan
8. Kone sammuttaa moottorit
9. Kone siirtyy takaisin valmiustilaan

### Huomioitava testin aikana

* Pallokoneessa tulee olla palloja

### Testin lopputilanne (End-State)

Pallokone on valmiustilassa.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Pallo lentää koneesta

FAIL Pallo ei poistu koneesta