# DNS-palvelun toimintaperiaate

DNS (Domain Name Services) on globaali hajautettu tietokanta, jonka avulla verkkojen ja tietokoneiden nimet voidaan vaihtaa niiden IP-osoitteisiin nimikyselyjä tekemällä. Järjestemän periaatekaavio on kuvattu alle:

<img alt="image" src="https://github.com/user-attachments/assets/32464954-b1d2-4fb3-8890-3229a2662dce" />

Koko palvelua ylläpitää 13 kpl identtisiä DNS-palvelimia, joiden ainoa tehtävä on ohjata nimikyselyitä tekevät tietokoneet kysymään tietoja seuraavan tason palvelimilta. Nämä palvelimet vastaavat verkkotunnustyypeistä, kuten com, biz, net, edu, org tai kansallisista verkoista kuten fi, se, tai uk. Nämä puolestaan taas välittävät kyselyt edelleen organisaatiotason nimipalvelimille. Erittäin suurissa organisaatioissa voi vielä olla organisaatioyksikkökohtaisia nimipalvelimia, kuten kuvan esimerkissä IBM:n organisaatiolla on EMEA (Europe Middle East Africa) organisaatioyksikkö, jolla on omat nimipalvelimet. Pienemmillä organisaatioilla ei välttämättä ole lainkaan omia nimipalvelimia, vaan ne ostavat palvelun omalta internet-operaattoriltaan.

Työasema kysyy osoitetta aina ensin omalta DNS-palvelimelta. Nykyisin oma DNS-palvelin ohjaa kyselyn tarvittaessa eteenpäin oman operaattorin DNS-palvelimelle. Haettava tieto löytyy todennäköisesti operaattorin palvelimen välimuistista, koska joku toinen operaattorin asiakas on hakenut samaa tietoa. Jos tietoa ei löydy yhdestäkään forwarders-ketjun palvelimesta, kysely tehdään juuresta, joka palauttaa listan päätason (com) nimipalvelinten IP-osoitteista. Tämän perusteella sitten jatketaan eteenpäin, kunnes palvelimen omistajan DNS-palvelin löytyy ja palauttaa www-palvelimen osoitteen.

Täydelliseen DNS-nimeen kuuluu koko polku koneen nimestä juureen. Tämä ns. FQDN-nimi (Fully Qualified Domain Name) on esimerkin tapauksessa `www.emea.ibm.com.`.

> :warning: Microsoftin käyttöliittymissä FQDN saattaa vaatia viimeisen pisteen pois jättämisen. Samassa työkalussa voi olla tilanne, jossa joihinkin kenttiin, joiden nimessä on FQDN-lyhenne, nimi tulee juuren tunnistella ja joissakin se pitää jättää pois. Tilanne selviää kuitenkin lukemalla virheilmoitukset huolella.

## DHCP-palvelun toimintaperiaate

Jos verkon laitteille ei määritellä kiinteitä IP-asetuksia, ne voidaan hakea joko DHCP-palvelimelta (Dynamic Host Configuration Protocol) tai BOOTP-palvelimelta (Bootsrap Protocol). Työasemat ja palvelimet käyttävät nykyisin lähes poikkeuksetta DHCP-palvelimia. Niissä on usein myös BOOTP-tuki.

<img alt="image" src="https://github.com/user-attachments/assets/a0087b00-60c0-41db-97dd-52f43b304e84" />

Kun kone, jolla ei ole IP-asetuksia käynnistyy, se lähettää **DHCP Discovery** sanoman verkon kaikille koneille (levitysviesti eli broadcast), jossa se kysyy onko verkossa DHCP/BOOTP-palvelinta. Jos lähiverkkosegmentistä löytyy DHCP-palvelin se vastaa viestiin **DHCP Offer**-viestillä (tarjous), joka sekin on osoitettu verkon kaikille koneille (koska DHCP-asiakkaalla ei vielä ole osoitetta). Viestissä on koneelle asetukset. Se ei kuitenkaan voi ottaa niitä heti käyttöön, vaan sen on tehtävä asetustilaus **DHCP Request**. Saatuaan tilauksen palvelin kuittaa tilauksen tilausvahvistuksella **DHCP Ack**nowledgement. Tämän jälkeen kone voi alkaa käyttää saamiaan asetuksia. Microsoftin toteutuksessa kaikki viestit ovat broadcasteja, vaikka asiakkaalla onkin jo tiedossaan palvelimen IP- ja MAC-osoitteet. Kaikki DHCP-ohjlmistojen valmistajat eivät kuitenkaan ole käyttäneet kaikissa sanomissa levitysosoitteita.

Palvelin myöntää asetukset määräajaksi (lease time). Tyypillisesti tämä on 4 - 8 tuntia. Kun ajasta on kulunut puolet, DCHP-asiakas yrittää jatkaa määräaikaa lähettämälla DCHP Request -viesti uudelleen. Jos palvelin vastaa DHCP Ack -viestillä, asetusten käyttöä voi jatkaa. Jos saadaan kielteinen vastaus **DHCP Nak** (Not Acknowledged), pyydetään uudet asetukset lähettämällä DHCP Discovery -viesti. Tällöin myös palvelin voi vaihtua.



