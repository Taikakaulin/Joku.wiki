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

Tutkitaan, ettei pallo lennä liian kovaa, mutta silti riittävän pitkälle.

### Linkit

  * Vaatimus: [REQID10202]() Pallokoneen täytyy ampua pallo koneesta 
  * Käyttötapaus: [UC12345]()
  * Ominaisuus: []()

### Alkutilanne (Pre-state): 

Pallokone on valmiustilassa.

### Testiaskeleet (Test Steps)

1. Pallokone on valmiustilassa
2. Kone vastaanottaa ampumis kutsun
3. Koneen palloa heittävät moottorit käynnistyvät
4. Kone syöttää yhden pallon moottoreille
5. Pallo lentää koneesta
6. Kone odottaa uutta ampumis kutsua tietyn ajan
7. Kone sammuttaa moottorit
8. Kone siirtyy takaisin valmiustilaan

### Huomioitava testin aikana

* Pallokoneessa tulee olla palloja

### Testin lopputilanne (End-State)

Pallokone on valmiustilassa.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

--PASS Pallo lentää koneesta
--FAIL Pallo ei poistu koneesta