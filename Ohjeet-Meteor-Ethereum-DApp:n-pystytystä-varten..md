Tämän ohjeen tavoitteena on neuvoa lukijalle, kuinka Meteor-sovelluskehyksellä tehty verkkosivu saadaan kommunikoimaan Ethereum-lohkoketjun kanssa. Itse olen aloitteleva Meteor, sekä Ethereum älykkäiden sopimusten kehittäjä. Minulla ei ole valtavasti kokemusta kummastakaan, eli voin korkeintaan opastaa sinut alkuun.

Tämä ohje on lähinnä kehitystä ja prototyyppisovellusta varten. Neuvon sinulle, miten saat Ethereum-testiverkon käynnistymään paikallisella koneellasi. Se, miten saat sovelluksesi näkymään ulkomaailmaan, on asia erikseen (hävettää myöntää, etten ole itsekään tutustunut tähän vielä).

Olen itse Windows-ihminen, joten neuvon tämän ensisijaisesti Windowsin käyttäjän näkökulmasta.

###Tarvitset alkuun päästäksesi seuraavat ohjelmat, tiedot ja taidot:

- Lataa [Meteor](https://www.meteor.com/). On suositeltavaa että osaat ainakin sen perusteet. Tutorials-sivulla on ohjeita miten kehityksessä pääsee alkuun.

- Lataa uusin versio geth-ohjelmasta (geth.exe). Sen avulla voit käynnistää koneellasi Ethereum-virtuaalikoneen, jolle Meteor-sovelluksesi puhuu. [Tällä sivulla](https://www.ethereum.org/cli) neuvotaan alustakohtainen asennus, riippuen käytätkö Windowsia, Linuxia tai Macia. Sinun on ajettava geth.exe komentorivillä monta kertaa, joten suosittelen, että sijoitat sen hakemistoon, joka aukeaa ensimmäisenä, kun komentorivikehote avataan. Itselläni tämä on käyttäjäkansion juuri: C:\Users\Lauri\geth.exe

- Suosittelen, että otat käyttöön jonkin keinon jolla pystyt tarkastelemaan Ethereum-lohkoketjua. Tämä helpottaa elämääsi, koska pystyt etsimään tietoja lohkoketjusta paljon helpommin. Itse käytän ohjelmaa Ethereum Wallet. Voit myös käyttää ohjelmaa Mist, joka on ominaisuuksiltaan laajempi. On myös olemassa selaimessa tomiva Ethereum Wallet.

###Ohjeet

1) Käynnistä komentorivikehote. Navigoi komentorivissä paikkaan jossa geth-ohjelma on. Kirjoita tämä komento, niin saat testiverkon käyntiin:

geth --dev --rpc --rpccorsdomain "http://localhost:3000"

--dev -lipulla saat testiverkon käyntiin. Testiverkko on suljettu, eli sinne ei varmasti pääse ketään muuta temmeltämään.

--rpc, --rpccorsdomain ja "http://localhost:3000" -komennoilla saat virtuaalikoneen puhumaan samaan porttiin kuin millä lopulta käynnistät Meteorin. Näin Meteor osaa kommunikoida verkkosi kanssa.

2) Avaa Ethereum Wallet, luo tili jos sinulla ei vielä ole sellaista. Voit aivan yhtä hyvin antaa surkean ja helposti muistettavan salasanan, kuten "password". Kukaan muu ei tule hakkeroimaan verkkoasi ja vaikka onnistuisikin, pahimmassa tapauksessa hyökkääjä onnistuisi varastamaan tuhansia euroja monopolirahaa.

3) Avaa uusi komentorivikehote ja taas navigoi sillä paikkaan