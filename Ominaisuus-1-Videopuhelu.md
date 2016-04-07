# Ominaisuus Videopuhelu

* Ominaisuuden vastuuhenkilö: Pauli Kokkonen
* Status: Ehdotus

### Kuvaus

VideoPuhelu -ominaisuudella voi soittaa videopuhelun lemmikilleen, mikä toimii realiajassa. Videopuheluun pitää kirjautua sisään.


### Käyttötapaukset (Use Cases)


[[Käyttötapaus Videopuhelu]]
![](http://i.imgur.com/8oC9KS8.png)



### Alustavat käyttäjätarinat (User Stories)

* _Käyttäjänä haluan, että voin puhua huoletta lemmikkini kanssa ilman häiriötekijöitä._
* _Kehittäjänä toivon, että että videopuhelussa ei tulisi käyttäjästä aiheutuvia virheitä._
#3

### Käyttöliittymänäkymä/mock
![](http://i.imgur.com/SeJRl8r.png)
![](http://i.imgur.com/scha4J8.png)
![](http://i.imgur.com/vip4jaE.jpg)
![](http://i.imgur.com/PTwLllh.jpg)
[Linkki Mockiin](https://ninjamock.com/s/TZ11S)


### Ominaisuuteen liittyvät toiminnalliset vaatimukset

* Sisään voi kirjautua myös facebookin avulla.
* Käyttäjä voi vaihtaa salasanan

### Ominaisuuteen liittävät ei-toiminnalliset vaatimukset

* On oltava hyvät suojausalgoritmit, ettei käyttäjätunnuksia voida varastaa.
* Sovelluksen tulisi käyttää mahdollisimman vähän RAM muistia


### Ominaisuuteen liittyvät rajaukset

* Virheilmotuksen muodon on noudatettava standardia ZZZ123.1
* PetCapsule ei julkaise facebookissa mitään, jos käyttäjä päättää kirjautua sillä sisään


### Testauksessa huomioitavaa:

* Käyttäjäpalaute on otettava huomioon mahdollisimman aikaisessa vaiheessa
* Salasanojen ja tunnuksien tallentuminen serveriin

### Testauksessa huomioitavaa:

* [Testi: Kirjautuminen epäonnistui.](https://github.com/Taikakaulin/Joku/wiki/Testi-Kirjautuminen_ep%C3%A4onnistunut)
**Jotta tiedetään miten tältä vältytään!!
* [Testi Videopuhelu epäonnnistunut](https://github.com/Taikakaulin/Joku/wiki/Testi-Videopuhelu_ep%C3%A4onnistunut)
**Jotta saadaan optimoitua videopuhelu täydelliseksi!!







