### Testitapaus ID  : Videopuhelun epäonnistuminen/Suoratoiston laadun heikkeneminen

  * Testitapauksen suunnittelija: Pauli
  * Testitapauksen hyväksyjä: Hyväskyjä
  * Luontipvm : 31.03.2016

### Päivityshistoria

* versio 0.1 - 31.03.2016 - Hyväksyjä - testitapaus hyväksytty
* versio 0.1 - 31.03.2016 - Pauli- testitapaus luotu

### Testin kuvaus

Tutkitaan, että tomimiiko videopuhelu ongelmitta

### Testin tavoite

Tarkastetaan, ettei toiston laatu ei heikkene.

### Linkit

  * Vaatimus: [REQID10202]() Video ei huononna resoluutiota
  * Käyttötapaus: [UC12345]()
  * Ominaisuus: []()

### Alkutilanne (Pre-state): 

Videopuhelu soitetaan.

### Testiaskeleet (Test Steps)

1. Videopuheluun kirjaudutaan sisään
2. Asiakas valitsee soitettavan kohteen
3. Sovellus tarkistaa, että onko lemmikki online
4. Videopuhelu soitetaan
5. puhelu voidaan lopettaa ja kirjautua ulos

### Huomioitava testin aikana

* Vastapuolet ovat online

### Testin lopputilanne (End-State)

Asiakas palaa Videopuhelun clientiin.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Sovellus ilmoittaa, että toistossa on ongelmia+

FAIL sovellus kaatuu