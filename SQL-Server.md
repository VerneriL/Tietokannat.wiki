# SQL Server Express
Tietokannan asennustiedot löytyvät [Microsoftin viralliselta lataussivulta](https://www.microsoft.com/en-us/Download/confirmation.aspx?id=101064)

## Keskeiset asetukset

| Asetus | Arvo |
|---|---|
| Asennushakemisto | `C:\Program Files\Microsoft SQL Server\`|
| Instanssinimi | `SQLExpress` |
| Instanssi-ID | `SQLEXPRESS` |
| Aakkostus | `Finnish_Swedish_CI_AS` |
| Autentikaatio | Seka-autentikaatio (mixed mode), pääkäyttäjä koneen Admin-tunnus |
| SA:n salasana | Q2werty |
| Datahakemisto | `C:\Program Files\Microsoft SQL Server\MSSQL15.SQLEXPRESS\MSSQL\Data` |
| Lokihakemisto | `C:\Program Files\Microsoft SQL Server\MSSQL15.SQLEXPRESS\MSSQL\Data` |
| Varmistushakemisto | `C:\Program Files\Microsoft SQL Server\MSSQL15.SQLEXPRESS\MSSQL\Backup` |

Tietokannan hallintajärjestelmälle annettiin oikeudet levynhuoltoon ja R-kieli poistettiin käytöstä. `Filestream` otettiin käyttöön ja sallittiin siihen liittyvät etäyhteydet. Muutoin käytettiin oletusasetuksia.

## SQL Server Configuration Manager
Oletuksena SQL Server Express käyttää asetuksia, jotka on tarkoitettu paikalliselle tietokannalle. Jotta kolmannen osapuolen sovellukset voivat käyttää palvelimen tietokantoja on otettava käyttöön `TCP/IP` ja asetettava palvelin kuuntelemaan porttia `1433`.

![SSCM Pääikkuna](https://github.com/VerneriL/Tietokannat/blob/main/docs/pics/SSConfigurationManager_1.png)

SQL Server Service: uudelleen käynnistys
SQL Server Network Configuration: Palvelimen käyttämät protokollat
SQL Native Client 11.0 Configuration: Asiakasohjelmistojen protokollat
Aktivoidaan kaikki protokollat palvelin- että asiakassovelluksiin.

![TCP/IP Asetukset](https://github.com/VerneriL/Tietokannat/blob/main/docs/pics/SSCM_1.png)

1. Mene protokolliin
2. Valitse kaikkiin "enabled"
3. TCP Dynamic Port tyhjäksi, TCP Port: `1433`
Muutosten jälkeen SQL Server Service pitää käynnistää uudelleen.

## Palomuuri
SQL Server instanssi tarvitsee liikenteen sallimisen sen käyttämään TCP-porttiin. Jokaisella instanssilla on oma portti. Ensimmäisen instanssin porttinumero on `1433` Windows Defender palomuuriin luotiin sääntö `SQL Server default instance`

```
Name                  : {BE9680C0-9E01-4079-A418-4BD543678437}
DisplayName           : SQL Server default instance
Description           : Avattiin TCP-yhteys porttiin 1433
DisplayGroup          : 
Group                 : 
Enabled               : True
Profile               : Private
Platform              : {}
Direction             : Inbound
Action                : Allow
EdgeTraversalPolicy   : Block
LooseSourceMapping    : False
LocalOnlyMapping      : False
Owner                 : 
PrimaryStatus         : OK
Status                : The rule was parsed successfully from the store. (65536)
EnforcementStatus     : NotApplicable
PolicyStoreSource     : PersistentStore
PolicyStoreSourceType : Local
```

# SQL Server Management Studio SSMS
Graafinen hallintatyökalu asennettiin seuraavaan hakemistoon : `C:\Program Files (x86)\Microsoft SQL Server Management Studio 18`

## Asetusmuutokset
Sovelluskehitystä varten sallitaan tietokannan rakenteiden muuttaminen siten, että dataa sisältävä taulu voidaan tuhota. Asetus löytyy `Tools`-valikosta valinnasta `Options`.

![SQL Server  Management Studio Designer Options](https://github.com/VerneriL/Tietokannat/blob/main/docs/pics/Ssms_q2ip4gM21O.png)

Poistetaan valinta kohdasta `Prevent saving changes that require table re-creation`

# DBeaver
Testidatan syöttämiseen käytetään DBeaver-sovellusta. Se on tarkoitettu monitoimittajaympäristöön ja käyttää `JDBC`-ajureita. Yhteyden muodostuksen yhteydessä se lataa ajurin, jos sitä ei ole aiemmin asennettu tietokoneeseen. Asetukset ilmenevät seuraavasta kuvasta:

![DBeaver asetukset](https://github.com/VerneriL/Tietokannat/blob/main/docs/pics/dbeaverAsetukset.png)

1. Palvelimen IP-osoite tai nimi: paikallisessa koneessa joko `127.0.0.1` tai `localhost`
2. Palvelimen TCP-portti ` 1433`
3. Tietokannan nimi `Vuokraus`
4. Käyttäjän tunnistamistapa `Windows authentication`
5. Näytetään kaikki nimiavaruudet (schema)

Asetusten tekemisen jälkeen muistettava yhteyden toiminnan testaaminen `Test Connection`-painikkeella