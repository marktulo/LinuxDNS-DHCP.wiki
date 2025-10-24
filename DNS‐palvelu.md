# BIND DNS-palvelin
Palvelu on luotu ja konfiguroitu Webmin-liittymästä.

## Vyöhykkeiden luominen
Verkon nimipalvelua ylläpidetään tietokoneella, jossa sijaitsee ensisijainen vyöhyke. Tästä käytetään termiä `Master Zone`. Toinen nimipalvelin voi käyttää tästä tehtyä kopiota, jota kutsutaan termillä `Slave Zone`.

<img width="1920" height="911" alt="image" src="https://github.com/user-attachments/assets/9e49b404-0618-4288-8db2-8ec41d787c83" />

Vyöhykkeen luomisen jälkeen voidaan lisätä  IPv4-osoitetietueita (A record) valitsemalla vyöhyke ja painamalla `Add Record to Selected`.

<img width="1530" height="280" alt="image" src="https://github.com/user-attachments/assets/32221f18-d552-4de5-b688-2dca23394c41" />

Osoitetietueista annettavat tiedot:

<img width="1577" height="421" alt="image" src="https://github.com/user-attachments/assets/00098bbd-f6e8-4e94-b2e3-3c252d98ee7c" />

Jos tarvitaan käänteishakutiedot, syötetään samat arvot ja valitaan tietuetyypiksi `Reverse Address`.

> :warning: Kun tiedot on syötetty, palvelimen tietokanta pitää päivittää päivityspainikkeella ikkunan oikeasta yläkulmasta.
