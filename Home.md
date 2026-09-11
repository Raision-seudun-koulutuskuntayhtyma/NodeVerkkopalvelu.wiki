# Alkutoimet

Ennen projektin aloitusta ohjelmointiympäsritöön asennetaan **node.js**-kehitystyökalut ja ajoympäristö. Ne saa Windows-koneeseen osoitteesta: https://nodejs.org/en/download.

Työkalujen asennus tapahtuu **Powershell**-skriptin avulla. Jos koneessa ei ole sallittu skriptien suorittamista, anna seuraava komento:

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned
```

## Projketin luominen
Tehdään Githubiin repositorio ja kloonataan se paikalliselle koneelle. Alustetaan projekti antamalla komento `npm init` ja vastataan tietokoneen esittämiin kysymyksiin. Tallennetaan tämä tiedosto, jonka nimeksi tulee automaattisesti `package.json`. Lisätään web-palvelimen vaatimat kirjastot: `npm install express` ja `npm install express-handlebars`. Tämän jälkeen voidaan luoda projektin hakemistorakenne:

* `app.js` varsinainen palvelinohjelma
* `public`-kansio CSS, selainpään javascript sekä kuvat ja kuvakkeet tallennetaan tänne omiin alikansioihinsa
* `views`-kansio sivuja ja sivupohjia varten, akikansioiksi `layouts` ja `partials`.

![Projektin hakemistorakenne](https://github.com/Raision-seudun-koulutuskuntayhtyma/NodeVerkkopalvelu/blob/main/docs/Pictures/Structure.png)

_Express-sovelluksen hakemistorakenne. Javascript-kansio on nimetty väärin. Nimen pitäisi olla js, eikä jss._

## Sovelluksen ajaminen
Sovelluksen voi käynnistää Visual Studio Code:n komentokehotteesta (terminaalista) komennolla `node app`. Sovelluskehityksen aikana muutoksia tehdään paljon, jolloin kannattaa automatisoida palvelimen uudelleenkäynnistys. Sen voi tehdä asentamalla **nodemon**-sovelluksen. Se tapahtuu komennolla:

```shell
npm install -g nodemon
```
Asennuksen jälkeen sovellus käynnistetään komennolla `nodemon app`. Jos koodia muutetaan ja se tallennetaan, palvelin käynnistyy uudelleen automaattisesti.

