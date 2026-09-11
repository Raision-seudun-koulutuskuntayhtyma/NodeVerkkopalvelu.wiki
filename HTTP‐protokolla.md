# Hyper Text Transfer Protocol
Web-maailmassa selain (asiakas) lähettää Web-palvelimelle pyyntöjä, joihin palvelin vastaa virhekoodilla ja palauttaa mahdollisesti dataa. HTTP-protokolla (Hyper Text Transfer Protocol) on suojaamaton tapa lähettää tietoja web-palvelimen ja selaimen välillä. Jos halutaan pitää lähetettävät tiedot salassa, käytetään suojattua HTTP-protokollaa eli HTTPS-protokollaa (HTTP Secured), jossa kaikki liikenne on salakirjoitettua. Molemmat protokollat tarjoavat samat perussanomat ja vastaukset. Ne mahdollistavat **CRUD**-arkkitehtuurin (Create, Read, Update and Delete) mukaisten sovellusten kirjoittamisen. Seuraavassa taulukossa on HTTP-protokollan käyttämät nimitykset tietojen luomiseen, lukemiseen, päivittämiseen ja poistamiseen

| Komento | Tarkoitus | Node.js esimerkki |
|---|---|---|
GET | Sivun latauspyyntö | `app.get('/About',(req, res)...` About-sivun latauspyyntö
POST | Lähetetään dataa lomakkeella | `app.post('/join',(req, res)...` Jäsenlomakkeen tietojen lähettäminen / päivittämiseen
DELETE | Poistetaan jokin resurssi kokonaisuudessaan | `app.delete('/myBlog',(req, res)...` poistaa blogikirjoituksen
PUT | Päivitetään / lisätään pääasiassa yksittäistä tietoa | -
PATCH | Päivitetään osaa tietoja | - 
HEAD | Lähetetään dataa, esim. eväste ilman että siihen saadan vastauksena sivua

Lisäksi on olemassa muitakin metodeja, joihin voi tutustua tarkemmin [MDN-dokumentaatiosta](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods)


