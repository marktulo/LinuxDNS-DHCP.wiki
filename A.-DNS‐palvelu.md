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

