### Testitapaus ID  : PetCapsulen ovi on jäänyt auki

  * Testitapauksen suunnittelija: Markus
  * Testitapauksen hyväksyjä: Hyväksyjä
  * Luontipvm : 31.03.2016

### Päivityshistoria

* versio 0.1 - 31.03.2016 - Hyväksyjä - testitapaus hyväksytty
* versio 0.1 - 31.03.2016 - Markus - testitapaus luotu

### Testin kuvaus
PetCapsulen ovi on jäänyt auki vaikka sen pitäisi olla kiinni ja kissa on karannut.

### Testin tavoite

Käyttäjälle ilmoittaminen että ovi on jäänyt auki

### Linkit

  * Vaatimus: [REQID10203]() Käyttäjällä mahdollisuus laittaa hälytys päälle ja pois
  * Käyttötapaus: [UC12346]()
  * Ominaisuus: []()

### Alkutilanne (Pre-state): 

Sovellus pyörii taustalla

### Testiaskeleet (Test Steps)

1. Ovi on jäänyt auki
2. Käyttäjälle ilmoitetaan asiasta
3. Eläin poistuu kopista
4. Käyttäjälle hälytetään uudestaan

### Huomioitava testin aikana

* Hälytyksen pitää olla päällä
* Capsulen ovi pitää olla auki


### Testin lopputilanne (End-State)

Käyttäjä sammutta hälytyksen

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Sovellus ilmoittaa käyttäjälle oven auki jäämisestä ja eläimen poistumisesta

FAIL Sovellus ei ilmoittaa käyttäjälle oven auki jäämisestä ja eläimen poistumisesta