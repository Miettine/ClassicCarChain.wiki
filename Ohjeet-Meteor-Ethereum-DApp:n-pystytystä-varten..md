#Ohjeet Meteor Ethereum DApp:n pystytystä varten.

Tämän ohjeen tavoitteena on neuvoa lukijalle, kuinka Meteor-sovelluskehyksellä tehty verkkosivu saadaan kommunikoimaan Ethereum-lohkoketjun kanssa. Itse olen aloitteleva Meteor, sekä Ethereum älykkäiden sopimusten kehittäjä. Minulla ei ole valtavasti kokemusta kummastakaan, eli voin korkeintaan opastaa sinut alkuun.

Tämä ohje on lähinnä kehitystä ja prototyyppisovellusta varten. Neuvon sinulle, miten saat Ethereum-testiverkon käynnistymään paikallisella koneellasi. Se, miten saat sovelluksesi näkymään ulkomaailmaan, on asia erikseen (hävettää myöntää, etten ole itsekään tutustunut tähän vielä).

###Tarvitset alkuun päästäksesi seuraavat ohjelmat, tiedot ja taidot:

- Lataa [Meteor](https://www.meteor.com/). On suositeltavaa että osaat ainakin sen perusteet. Tutorials-sivulla on ohjeita miten kehityksessä pääsee alkuun.

- Lataa uusin versio geth-ohjelmasta (geth-executable). Sen avulla voit käynnistää koneellasi Ethereum-virtuaalikoneen, jolle Meteor-sovelluksesi puhuu. [Tällä sivulla](https://www.ethereum.org/cli) neuvotaan alustakohtainen asennus, riippuen käytätkö Windowsia, Linuxia tai Macia.

- Suosittelen, että otat käyttöön jonkin keinon jolla pystyt tarkastelemaan Ethereum-lohkoketjua. Tämä helpottaa elämääsi, koska pystyt etsimään tietoja lohkoketjusta paljon helpommin. Itse käytän ohjelmaa Ethereum Wallet. Voit myös käyttää ohjelmaa Mist, joka on ominaisuuksiltaan laajempi. On myös olemassa selaimessa tomiva Ethereum Wallet.

###Ohjeet

1) Käynnistä 