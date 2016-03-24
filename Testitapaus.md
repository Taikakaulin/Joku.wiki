### Testitapaus ID  : TCID1234

  * Testitapauksen suunnittelija: NarsuMan
  * Testitapauksen hyväksyjä: Tarhytti
  * Luontipvm : 26.06.2015

### Päivityshistoria

* versio 1.1 - 22.03.2016 - Tarhytti - pohjaan tehty kosmeettisia muutoksia
* versio 1.0 - 24.12.2015 - Tarhytti - testitapaus hyväksytty
* versio 0.1 - 26.06.2015 - Narsuman - testitapaus luotu

### Testin kuvaus

Tutkitaan lentääkö pallo ampuessa.

### Testin tavoite

Tutkitaan, ettei pallo lennä liian kovaa, mutta silti riittävän pitkälle.

### Linkit

  * Vaatimus: [REQID10202]() Asiakkaan kirjautumispyyntö palveluun saa kestää normaalisti korkeintaan (3) sekuntia   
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



### Testin lopputilanne (End-State)

Pallokone on valmiustilassa.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Pallo lentää koneesta
FAIL Pallo ei poistu koneesta