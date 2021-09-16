# Relaatiot
SQL-pohjaisissa tietokannoissa taulut liitetään toisiinsa relaatioiden avulla. Tämän tarkoituksena on varmistaa tietokannan tietojen järkevyys. Tästä käytetään nimitystä eheys (integrity). Tarkkaan ottaen taulujen yhteydessä puhutaan viite-eheydestä (referential integrity). Relaatiot syntyvät ns. normaalisoinnin tuloksena (normalization).

## Relaatiokaavion tulkinta
Relaatiot piirretään taulujen välille käyttäen vakiintunutta kuvaustapaa. Jossakin tietokannan hallintajärjestelmissä käytetään poikkeavia symboleita, mutta niiden käytön oppii nopeasti, kun standardikuvaustapa on tuttu.

![Relaatiosymboli](https://github.com/VerneriL/Tietokannat/blob/main/docs/pics/6_Symbolin-tulkinta.png)

1. Yksi (pystyviiva)
2. Nolla (rengas)
3. Monta (haarukka)

## Yksi-yhteen
Yksi-yhteen relaatio on sallittu, mutta tekee tietokannasta monimutkaisemman kuin olisi tarpeen. Seuraavassa kuvassa yksi-yhteen relaatio.

![Yksi-yhteen-relaatio](https://github.com/VerneriL/Tietokannat/blob/main/docs/pics/1_Yksi-yhteen-liitos.png)

Relaatio poistetaan ja sijoitetaan viiteavaintaulun sarakkeet perusavaintauluun.

![Purettu yksi-yhteen-liitos](https://github.com/VerneriL/Tietokannat/blob/main/docs/pics/2_Liitos_purettu.png)

> _Yhdellä asiakkaalla on yksi y-tunnus_

## Yksi-moneen
Tämä on relaatio, jota tavoitellaan. Esimerkiksi asiakkaalla on monta yhteyshenkiöä. Yhteyshenkilöiden tiedot sijoitetaan omaan tauluun ja rivit kytketään asiakkaaseen viiteavaimen (foreign key) avulla.

![Yksi-moneen relaatio](https://github.com/VerneriL/Tietokannat/blob/main/docs/pics/3_Yksi-moneen-liitos.png)

> Yhdella asiakkaalla on monta yhteyshenkilöä

## Monta-moneen
Monta-moneen-relaatio on kielletty. Se puretaan kahdeksi yksi-moneen-relaatioksi uuden taulun eli ns. välittävän käsitteen avulla.

![Monta-moneen-relaatio](https://github.com/VerneriL/Tietokannat/blob/main/docs/pics/4_Monta-moneen-liitos.png)

Seuraavassa kuvassa on esimerkki relaation purkamisesta kahdeksi yksi-moneen relaatioksi:

![Relaation_purku](https://github.com/VerneriL/Tietokannat/blob/main/docs/pics/5_Valittava-kasite.png)

# Liitokset
Kun tietokannasta halutaan tehdä kyselyitä (query), on oikean tulosjoukon (result set) saamiseksi kerrottava, millä tavalla taulut liittyvät toisiinsa. Joissakin tietokannan hallintajärjestelmissä relaatioiden perusteella tehdään automaattisesti liitokset eri taulujen välille. Useimmissa tapauksissa ohjelmoija, joka kirjoittaa kyselyä, joutuu määrittelemään liitosehdot käsin vastaamaan käsitemallin relaatioita. Perusliitostyypit ilmenevät seuraavasta taulukosta:

| Liitos | Käyttötarkoitus |
|---|---|
Sisäliitos (inner join) | tulosjoukkoon tulevat ne rivit molemmista tauluista, joissa hakukriteeri on sama.
Ulkoliitos (outer join) | tulosjoukkoon tulee toisesta taulusta kaikki rivit ja toisesta ne, joissa hakukriteeri on sama.
Luonnollinen liitos (natural join) | kuten sisäliitos, mutta kriteerejä ei tarvitse kirjoittaa.

## Sisäliitos
Yleisin ja tärkein taulujen välinen liitos. Tulosjoukkoon tulevat vain ne rivit, missä määriteltyjen sarakkeiden arvot ovat samat. Seuraavassa koodikatkelmassa on esimerkki vuokraustietokannasta:

```sql
-- Haetaan kaikki asiakkaat, joilla on vuokraus
SELECT vuokraus.asiakasnumero, asiakas.yritys, asiakas.postitoimipaikka
FROM vuokraus INNER JOIN asiakas ON vuokraus.asiakasnumero = asiakas.asiakasnumero
```

Tulosjoukkoon (result set) tulevat vain niiden asiakkaiden tiedot, joiden asiaksnumero löytyy vuokraus-taulusta.

Samaan lopputulokseen pääsee myös perinteisiä ehtoja käyttämällä:

```sql
-- Haetaan kaikki asiakkaat, joilla on vuokraus
SELECT vuokraus.asiakasnumero, asiakas.yritys, asiakas.postitoimipaikka
FROM vuokraus, asiakas
WHERE asiakas.asiakasnumero = vuokraus.asiakasnumero
```

## Ulkoliitokset
Ulkoliitoksia on kolmea eri tyyppiä: vasen (left), oikea (right) ja täydellinen (full) ulkoliitos. SQLite tukee kuitenkin ainoastaan vasenta ulkoliitosta. Siinä ensin mainitusta (vasemmasta) taulusta saadaan kaikki rivit ja oikeasta taulusta ne rivit, joissa on sama tieto. Esim:

```sql
SELECT asiakas.asiakasnumero, asiakas.yritys, asiakas.postinumero, asiakas.postitoimipaikka, asiakas.laskutusosoite, yhteyshenkilo.etunimi, yhteyshenkilo.sukunimi 
FROM asiakas LEFT OUTER JOIN yhteyshenkilo ON asiakas.asiakasnumero = yhteyshenkilo.asiakasnumero
ORDER BY postitoimipaikka;
```