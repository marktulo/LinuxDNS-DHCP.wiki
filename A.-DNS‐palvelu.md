# BIND DNS-palvelin
Palvelu on luotu ja konfiguroitu Webmin-liittymästä.

## Vyöhykkeiden luominen
Verkon nimipalvelua ylläpidetään tietokoneella, jossa sijaitsee ensisijainen vyöhyke. Tästä käytetään termiä `Master Zone`. Toinen nimipalvelin voi käyttää tästä tehtyä kopiota, jota kutsutaan termillä `Slave Zone`.

<img alt="image" src="https://github.com/user-attachments/assets/9e49b404-0618-4288-8db2-8ec41d787c83" />

Vyöhykkeen luomisen jälkeen voidaan lisätä  IPv4-osoitetietueita (A record) valitsemalla vyöhyke ja painamalla `Add Record to Selected`.

<img alt="image" src="https://github.com/user-attachments/assets/32221f18-d552-4de5-b688-2dca23394c41" />

Osoitetietueesta annettavat tiedot:

<img alt="image" src="https://github.com/user-attachments/assets/00098bbd-f6e8-4e94-b2e3-3c252d98ee7c" />

Jos tarvitaan käänteishakutiedot on luotava käänteishakuvyöhyke (reverse lookup zone).

<img alt="image" src="https://github.com/user-attachments/assets/5e035cb3-cc4f-4370-9a12-bd8f4548d173" />

Vyöhykkeen luomisen jälkeen siihen voidaan alkaa syöttää tietoja. Käytännössä käänteihakuja tarvitaan postipalvelimien yhteydessä. Postia vastaanottava palvelin haluaa selvittää IP-osoitteen perusteella, minkä niminen palvelin sähköpostia lähettää. Tarkoitus on vaikeuttaa roskapostittamista.

<img alt="image" src="https://github.com/user-attachments/assets/d6e28286-77f7-46bf-b863-d1495983fb6a" />

> :warning: Kun tiedot on syötetty, palvelimen tietokanta pitää päivittää päivityspainikkeella ikkunan oikeasta yläkulmasta.

Palvelimen toiminnan voi tarkistaa oikean koneen (VMWare Host) kautta Windows:n `nslookup`-komennolla

<img alt="image" src="https://github.com/user-attachments/assets/c28ff408-18a4-4d07-9849-d9187f845884" />

Vyöhyketidot voi tarkistaa seuraavasti
```
mikav@debian-dns-dhcp:/var/lib/bind$ cat net2.intra.hosts 
$ttl 1H
net2.intra.	IN	SOA	debian-dns-dhcp. support.net2.intra. (
			2025102802
			1H
			10M
			5D
			1H )
net2.intra.	IN	NS	debian-dns-dhcp.
virtualcampus	IN	A	192.168.231.102
ope	IN	A	192.168.231.1
```
Vastaavasti käänteishakuvyöhyke näyttää seuraavalta:
```
mikav@debian-dns-dhcp:/var/lib/bind$ cat 192.168.231.rev 
$ttl 3600
231.168.192.in-addr.arpa.	IN	SOA	debian-dns-dhcp. hostmaster.net2.intra. (
			2025102801
			3600
			600
			1209600
			3600 )
231.168.192.in-addr.arpa.	IN	NS	debian-dns-dhcp.
1.231.168.192.in-addr.arpa.	IN	PTR	opettaja.net2.intra.
```
## Muita verkkoja koskevien kyselyiden välittäminen

DNS-palvelin vastaa vain siitä verkosta, jonka Master-palvelimena se toimii. Muita verkkoja koskevat kyselyt ohjataan eteenpäin. Tämä tehdään määrittelemälle **Forwarder**-palvelimia. Rasekon labraverkoista kyselyt ohjataan edelleen Rasekon sisäisille DNS-palvelimille, jotka löytyvät osoitteista `10.66.0.2` ja `10.66.0.3`. Lisäksi voidaan käyttää oman operaattorin tai esim. Googlen nimipalvelimia, kuten osoitteesta `8.8.8.8` löytyvää DNS-palvelinta. Asetukset tehdään `Forwarding And Transfers`-painikkeella. Se avaa seuraavan ikkunan:

<img alt="image" src="https://github.com/user-attachments/assets/802400d6-8aac-4d47-b223-5652db44e466" />

# Windows Server DNS

Kun luodaan Windows-pohjainen verkko, ensimmäisenä rakennetaan hakemistopalvelu **Active Directory (AD)**. Hakemistopalvelin-roolin yhteydessä asennetaan myös DNS-palvelin. Ensimmäinen AD-palvelin toimii ns. **Global Catalog Server (GC)**-hakemistona ja sen asennuksen yhteydessä luodaan ns. hakemistopuiden metsä (forest). Seuraavat AD-palvelimet lisätään tähän metsään. Kun Widows-toimialueeseen tehdään konetilejä, laitteiden tiedot tulevat DNS-palveluun automaattisesti. Ei-Windows-koneille tehdään yleensä DNS-tietueet käsin.

<img alt="image" src="https://github.com/user-attachments/assets/3b4b9408-3eb0-4529-91f3-6ebf072919dd" />

*Ensimmäisen palvelimen DNS-tietueet*

## Tietueen lisääminen käsin.

Osoitetietueet voi lisätä käsin valitsemalla vyöhykekansion ja valitsemalla hiiren 2-painikkeen valikosta `New Host (A or AAAA)`. Jos halutaan luoda käänteishakutietueita, on ensin luotava niitä varten käänteishakuvyöhyke.

<img alt="image" src="https://github.com/user-attachments/assets/db252a0f-0894-40b5-aaca-94808c1470e0" />

*Service-tietue, jonka avulla on määritelty Windows-lisenssien aktivointipalvelin koulun laboratorioverkosta.*

Laboratorioverkon aktivointipalvelin aktivoi Microsoft Academy ohjelmaan liittyvistä asennusmedioista tehdyt palvelimet. Sen käyttämiseksi tarvitaan tieto siitä, mistä koneesta palvelu löytyy. Edellisessä kuvassa näkyvät tarvittavat asetukset.


