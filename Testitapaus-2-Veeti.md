### Testitapaus ID  : Kirjautumisen epäonnistuminen/tunnuksien unohtaminen

  * Testitapauksen suunnittelija: Pauli
  * Testitapauksen hyväksyjä: Hyväksyjä
  * Luontipvm : 31.03.2016

### Päivityshistoria

* versio 0.1 - 31.03.2016 - Hyväksyjä - testitapaus hyväksytty
* versio 0.1 - 31.03.2016 - Pauli- testitapaus luotu

### Testin kuvaus
Tutkitaan, että miten menetellä jos sisäänkirjautuminen epäonnistuu

### Testin tavoite

Käyttäjän auttaminen ja opasteet kirjautumisessa aiheutuvissa ongelmissa

### Linkit

  * Vaatimus: [REQID10202]() Käyttäjällä mahdollisuus vaihtaa salasana
  * Käyttötapaus: [UC12345]()
  * Ominaisuus: []()

### Alkutilanne (Pre-state): 

KIrjautumisruutu

### Testiaskeleet (Test Steps)

1. Sovellus on sisäänkirjautumisvaiheessa
2. Käyttäjä syöttää tunnukset tai kirjautuu Facebookin tunnuksilla
3. Palvelin tarkista kirjautumistunnuksen ja salasanan
4. Käyttäjä unohtanut salasanan
5. Käyttäjä vaihtaa salasanan linkistä, jossa opastus
6. Käyttäjä kirjautuu uusilla tunnuksilla sisään

### Huomioitava testin aikana

* Salasanan pitää olla väärä/unohdettu


### Testin lopputilanne (End-State)

Käyttäjä kirjautuu sisään uusilla tunnuksilla

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Sovellus ilmoittaa käyttäjälle, että salasana on väärä

FAIL Käyttäjä ei pääse kirjautumaan sisään, PetCapsulen tunnuksilla (Käyttäjällä ei ole Facebookkia)