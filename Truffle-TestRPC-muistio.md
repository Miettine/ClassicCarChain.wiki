http://truffle.readthedocs.io/en/latest/getting_started/project/

Truffle vaatii Ethereum clientin toimiakseen. Ethereum client on joko TestRPC kehittäessä, tai geth, kun haluat lähettää sopimuksesi oikeaan lohkoketjuun.

Truffle on sovelluskehys, jossa on mukana contractien kääntäminen ja automaattisten testien ajaminen. En usko että tarvitsen tämän kokoisessa projektissa testien ajamista. Tämä ei ole mikään laaja tuotanto, jossa tulen tekemään satojen koodirivien pituisia Solidity sopimuksia ja kirjastoja. Tähän työhön kuuluu loppujen lopuksi vain yksi sopimus. Voin aivan yhtä hyvin kääntää sopimukseni Solidity-online compilerissa. Epäilen, että Trufflesta saamani hyöty jää pieneksi. 

Huomattava ongelma työskentelyssäni on Ethereum-testiverkossa kokemani hitaus. Kuulemani mukaan TestRPC:llä maksutapahtumia ja kutsuja voi tehdä välittömästi, eikä tarvitse odottaa tiivisteiden ratkaisemista. Luulen että TestRPC on asia johon minun kannattaa panostaa.

Saisinkohan jotenkin sidottua TestRPC:n ethereum walletiin? Saisinkohan ajettua komentoja testrpc:llä?

Mistin voi ilmeisesti käynnistää terminaalilla, ja sille voi kertoa rpc-portin tähän tyyliin:
http://ethereum.stackexchange.com/questions/10104/trying-to-connect-mist-ethereum-wallet-with-testrpc

####Kokeilu:

1) Käynnistä geth-testiverkko

2) Käynnistä testrpc ja tee haarukka (heh) geth-solmustasi (suomenkieli on huvittavaa ohjelmistokehityksessä).

testrpc tulostaa haarukoidun lohkoketjun osoitteen (vai miksi sitä pitäisi kutsua). Esim:

Listening on http://localhost:8546

3) Käynnistä Mist komennolla:
Mist --rpc localhost:8546

Tulee error, koska mistillä ei ole pääsyä siihen?

---

https://karl.tech/intro-guide-to-ethereum-testnets/

---

https://medium.com/@ConsenSys/a-101-noob-intro-to-programming-smart-contracts-on-ethereum-695d15c1dab4#.fesa12gn5

---

Sain TestRPC:n käyntiin ja sain Mistin käynnistämään testRPC:n. Tulee kumminkin virheilmoitus, aina kun yritän tehdä lohkoketjulle jotain:

message: 'Error: RPC method personal_signAndSendTransaction not supported.

TestRPC:ssä on tuettu komento eth_sendTransaction ja eth_sendRawTransaction.

Käytin kokeilemisseen vanhaa Mist-versiota 0.8.5. Onko mahdollista, että Mist yrittää käyttää vanhentuneita komentoja, joita ei ole TestRPC:ssä? Kokeilen päivittää Mistin uusimpaan versioon 0.8.7

Toivottavasti toimii...

... Ei se auttanut. Sama virhe

Kokeilin vastaavaa ethereum walletilla. Sama virhe sielläkin.

---

http://truffleframework.com/docs/getting_started/installation

Trufflen oppaan mukaan Trufflea kannattaa käyttää Git BASHilla sen sijaan, että käyttäisi komentorivillä. Kun testasin, niin GitBASH oikeasti tekikin jotain. Komentorivi ei toiminut.

---

Jos nyt haluat käyttää trufflea testaamiseen, joudut opettelemaan Mocha-sovelluskehyksen.

http://truffleframework.com/docs/getting_started/testing

En yksinkertaisesti voi odottaa 15 min per tapahtuma testiverkossani. Luulen että tämä on pienempi vaiva, ja sitäpaitsi hyvin hyödyllistä oppia ohjelmistotestausta työelämääkin varten.

---

Kun käynnistät trufflen, aja GitBashissä ensin:

testrpc

Tämän jälkeen avaa toinen git bash, ja aja testit:

truffle test

---

http://ethereum.stackexchange.com/questions/5743/all-cases-when-solidity-compiles-to-invalid-jump-destination

Hyvä tietää: throw -komento peruu kaikki maksutapahtuman tilimuutokset. Se saa myös aikaan laittoman hyppypaikan (jump destination).

---