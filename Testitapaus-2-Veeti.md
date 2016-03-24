### Testitapaus ID  : Pallokone tyhjä

  * Testitapauksen suunnittelija: Veeti
  * Testitapauksen hyväksyjä: Hyväskyjä
  * Luontipvm : 24.03.2016

### Päivityshistoria

* versio 0.1 - 24.03.2016 - Hyväksyjä - testitapaus hyväksytty
* versio 0.1 - 24.03.2016 - Veeti - testitapaus luotu

### Testin kuvaus

Tutkitaan toimiiko kone odotetusti pallokoneen ollessa tyhjä

### Testin tavoite

Tarkastetaan, ettei pallokone yritä ampua palloa koneesta sen ollessa tyhjä.

### Linkit

  * Vaatimus: [REQID10202]() Pallokoneen ei tule yrittää ampumisfunktiota
  * Käyttötapaus: [UC12345]()
  * Ominaisuus: []()

### Alkutilanne (Pre-state): 

Pallokone on valmiustilassa.

### Testiaskeleet (Test Steps)

1. Pallokone on valmiustilassa
2. Kone vastaanottaa ampumis kutsun
3. Kone tutkii onko koneessa palloja
4. Kone ilmoittaa käyttäjälle, että se on tyhjä
5. Kone siirtyy takaisin valmiustilaan

### Huomioitava testin aikana

* Pallokoneen tulee olla tyhjä

### Testin lopputilanne (End-State)

Pallokone on valmiustilassa.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Kone ilmoittaa käyttäjälle olevansa tyhjä

FAIL Pallokone yrittää laukaista pallon, vaikka se on tyhjä