#### Tehty Asiantuntijaviestintä-opintojaksoa varten.

Tämän ohjeen tavoitteena on neuvoa lukijalle, kuinka Meteor-sovelluskehyksellä tehty verkkosivu saadaan kommunikoimaan Ethereum-lohkoketjun kanssa. Itse olen aloitteleva kehittäjä Meteorin, sekä Ethereumin älykkäiden sopimusten parissa. Minulla ei ole valtavasti kokemusta kummastakaan, eli voin korkeintaan opastaa sinut alkuun.

Tämä ohje on lähinnä kehitystä ja prototyyppisovellusta varten. Neuvon sinulle, miten saat Ethereum-testiverkon käynnistymään paikallisella koneellasi.

Olen itse Windows-ihminen, joten neuvon tämän ensisijaisesti Windowsin käyttäjän näkökulmasta.

###Tarvitset alkuun päästäksesi seuraavat ohjelmat, tiedot ja taidot:

- Perusymmärrys lohkoketjutekniikasta. Tekniikka on hyvin outo luonteeltaan, ja voi vaatia päiväkausien opiskelua. Netistä löytää avuliasta materiaalia Googlella ja YouTubesta. Suosittelen, että aloitat opiskelemalla Bitcoinin tekniikan perusteet.

- Lataa [Meteor](https://www.meteor.com/). On suositeltavaa että osaat ainakin sen perusteet. Tutorials-sivulla on ohjeita, miten kehityksessä pääsee alkuun.

- Lataa uusin versio geth-ohjelmasta (geth.exe). Sen avulla voit käynnistää koneellasi Ethereum-virtuaalikoneen, jolle Meteor-sovelluksesi puhuu. [Tällä sivulla](https://www.ethereum.org/cli) neuvotaan alustakohtainen asennus, riippuen käytätkö Windowsia, Linuxia tai Macia. Näiden ohjeiden aikana sinun on ajettava geth.exe komentorivillä monta kertaa. Suosittelen, että sijoitat ohjelman hakemistoon, joka aukeaa ensimmäisenä kun komentorivikehote avataan. Itselläni tämä on käyttäjäkansion juuri: C:\Users\Lauri\geth.exe

- Ota käyttöön jonkin keino, jolla pystyt tarkastelemaan Ethereum-lohkoketjua. Itse käytän ohjelmaa [Ethereum Wallet](https://www.ethereum.org/). Voit myös käyttää ohjelmaa Mist, joka on ominaisuuksiltaan laajempi. On myös olemassa selaimessa toimiva Ethereum Wallet. Ethereum-lohkoketjujen ohjelmisto on aika sekavaa. Ymmärtääkseni kehittäjäyhteisö ei ole päässyt yksimielisyyteen siitä, minkä ohjelmien kehitys on kannattavinta. Itse olen tottunut käyttämään Ethereum Wallet:ia.

###Ohjeet

#### 1) Luo Ethereum-testiverkko
Käynnistä komentorivikehote. Navigoi komentorivissä paikkaan jossa geth-ohjelma on. Kirjoita tämä komento, niin saat testiverkon käyntiin:
```
geth --dev --rpc --rpccorsdomain "http://localhost:3000"
```
--dev -lipulla saat testiverkon käyntiin. Testiverkko on suljettu, eli sinne ei varmasti pääse ketään muuta temmeltämään.

--rpc, --rpccorsdomain ja "http://localhost:3000" -komennoilla saat virtuaalikoneen puhumaan samaan porttiin kuin millä lopulta käynnistät Meteorin. Näin Meteor osaa kommunikoida verkkosi kanssa.

#### 2) Tee Ethereum Wallet -tili

Avaa Ethereum Wallet, ja luo tili. Voit aivan yhtä hyvin antaa surkean ja helposti muistettavan salasanan, kuten "password". Kukaan muu ulkomaailmassa ei edes kykene yhdistämään kehitysverkkoosi. Päätililläsi on kehitysverkossa aluksi 5 Eetteriä rahaa. Oikeassa Ethereum-verkossa tällä summalla olisi arvoa, ja voisit ostaa sillä oikeita hyödykkeitä. Testiverkossasi raha on täysin arvotonta.

#### 3) Käynnistä Miner Node

Seuraavaksi aloitat monopolirahan tuotannon. Avaa uusi komentorivikehote ja taas navigoi sillä paikkaan jossa geth.exe on. Kirjoita:
```
geth --dev attach
```
Näin saat Ethereum-virtuaalikoneen Javascript-konsolin käyntiin. Kirjoita tähän konsoliin komento:
```
miner.start()
```
Käynnistit juuri lohkoketjuusi miner noden. Tämä ratkoo lohkoketjuusi uusien lohkojen tiivisteitä. Kun tietokoneesi onnistuu ratkaisemaan lohkon tiivisteen, saat siitä palkkioksi hieman lisää Eetteriä. Jos käyt seuraavan muutaman tunnin ajan katsomassa Ethereum Walletin näkymää, näet, että rahavarasi kasvavat hitaasti ajan myötä. Tässä ei ole pelkästään kyse rahan tuottamisesta, vaan tarvitset miner noden, jotta saat lähetettyä ketjuun uusia sopimuksia ja todennettua maksutapahtumia.

#### 4) Valmistele Meteor yhteyttä varten

Seuraavat ohjeet käyttävät [tätä ohjetta](https://github.com/ethereum/wiki/wiki/Dapp-using-Meteor) lähteenä. Lisää sovellukseesi paketti ethereum:web3. Tämä on Meteoria varten tehty Javascript-rajapinta, joka osaa puhua Ethereum-virtuaalikoneelle.

Luo Meteoria varten lib-kansioon init.js, johon kirjoitat seuraavan koodin:
```
if(typeof web3 === 'undefined')
    web3 = new Web3(new Web3.providers.HttpProvider('http://localhost:8545'));
```
#### 5) Testaa yhteys
Mene internet-selaimella sivulle http://localhost:3000 . Kirjoita selainkonsoliisi seuraava komento: 
```
web3.eth.accounts
```
Vastaukseksi konsoli tulostaa kaikki Ethereumissa olevat tilinumerosi, esimerkiksi:
```
['0x5DCF765d1e2AcBad891Fd6143149D051EB300038', '0x7F42eC997E1b81A0a09FED2Cc7dD20af2a0041Cd']
```
Jos onnistut tässä, tiedät että olet onnistuneesti implementoinut Meteorin ja Ethereumin välisen yhteyden.

###Entä mitä nyt?

Etsi netistä lohkoketjuista kertovia artikkeleja, niin saat ideoita, mitä sovelluksia voit tehdä. Tutki [web3-rajapintoja](https://github.com/ethereum/wiki/wiki/JavaScript-API). Kirjoita Ethereum-älykkäitä sopimuksia. Käytä luovuuttasi, ja tee jokin häikäisevän hieno sovellus Meteorilla! Lohkoketjutietokanta on ihmeellinen tulevaisuuden tekniikka. Mahdollisuudet ovat rajattomia!