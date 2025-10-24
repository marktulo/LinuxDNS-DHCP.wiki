# Käyttöjärjestelmän asennus
VMWare-virtuaalikoneeseen on 

| Asetus | Arvo |
|---|---|
konenimi | `virtualcampus`
verkkoalue | `starasoft.intra`
root-käyttäjän salasana | `Q2werty7`
ensimmäinen käyttäjä | User
ensimmäisen käyttäjän tunnus | `user`
IP-osoite | `192.168.231.111/24`
DNS-palvelimet | `10.66.0.2`
Reititin | `192.168.231.2`

Virtuaalikone toimii `vmnet2`-verkossa, jossa ei ole DNS-palvelua tai DHCP-palvelinta. Verkossa on NAT-palvelin, joka mahdollistaa internetin käyttämisen. Tämän koneen tarkoitus on tuottaa nämä puuttuvat palvelut.

Asennuskieli on US-englanti, maa- ja näppäimistöasetukset Suomi.

# Toimet käyttöjärjestelmän asennuksen jälkeen

1. Lisätään ensimmäinen käyttäjä `sudoers`-ryhmään pääkäyttäjänä:

```shell
su -
usermod -aG sudo user
```
Lisäyksen jälkeen kirjaudutaan ulos tai käynnistetään kone uudelleen.

2. Poistetaan näytön lukitus pois käytöstä joko virranhallinta-asetuksista tai komennolla:

```shell
gsettings set org.gnome.desktop.session idle-delay 0
```
> :warning: Edellinen komento suoritetaan peruskäyttäjänä.

3. Otetaan `curl`-komento käyttöön:

```shell
sudo apt install curl
```

4. Asennetaan **Webmin**-hallintasovellus

Haetaan tarvittavat komponentit webmin-repositoriosta

```shell
curl -o webmin-setup-repo.sh https://raw.githubusercontent.com/webmin/webmin/master/webmin-setup-repo.sh
sudo sh webmin-setup-repo.sh
```

Varsinainen asennus tehdään komennolla

```shell
sudo apt-get install --install-recommends webmin usermin
```
Asennuksen onnistuminen testataan selaimella url-osoitteessa `https://192.168.231.111:10000`. Webmin-palvelimella on sen itse myöntämä varmenne (certificate), minkä aitoutta selain ei pysty varmentamaan. Tästä syystä on erikseen sallittava sivustoon siirtyminen.