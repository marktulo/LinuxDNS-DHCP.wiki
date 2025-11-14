# DHCP-palvelin

Palvelimen tehtävänä on antaa verkon koneille niiden tarvitsemat IP-osoitteet. Webmin-sovelluksessa valitaan Servers-valikosta **DHCP Server** ja luodaan uusi osoitealue `Add a new subnet`-painikkeella. Määritykset näkyvät seuraavassa esimerkissä, jossa jaetaan osoitesarjan osoitteista väli `192.68.231.128 - 240` verkon DHCP-asiakkaille. Yksinkertaisissa testausverkoissa ei erikseen tarvitse määritellä erillisiä osoitevarantoja (Address Pool). Suuremmissa yritysverkoissa ja erityisesti releointiagentteja käytettäessä, niitä tarvitaan.

<img alt="image" src="https://github.com/user-attachments/assets/1c7b7a54-8e3c-4989-952f-8b4020ac1e49" />

Jaettavien IP-osoitteiden ja maskin lisäksi tarvitaan tiedot mm. reittimien ja nimipalvelimien IP-osoitteista. Ne saadaan määriteltyä `Edit Client Options`-painikkeella:

<img alt="image" src="https://github.com/user-attachments/assets/a5637266-9f28-4e40-96ad-2bff5fbbca2e" />