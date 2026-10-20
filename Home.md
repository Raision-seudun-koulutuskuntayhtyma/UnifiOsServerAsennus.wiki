# Virtuaalikoneen asentaminen
Luodaan Debian 13 virtuaalikone oletusasetuksin.

| Asetus | Arvo |
|---|---|
Prosessorit / ytimet | 2
RAM | 2 GB
Levytila | 40 GB
Verkkokortti | NAT (VMNet 2) asennuksen aikana

## Toimet käyttöjärjestelmän asentamisen jälkeen

1. Päivitetään pakettiluettelo:
```bash
apt update
apt upgrade
```
2. Lisätään **CURL**:
```bash
apt install curl
```
3. Asennetaan **Podman**-kontainerisointisovellus
```bash
apt install podman
```
4. Haetaan selaimella **UniFi OS Server** osoitteesta https://ui.com/download ja valitaan sivulta oikea versio (Linux x64) tai suoritetaan lataus `curl`-komennolla:

```bash
curl -o https://fw-download.ubnt.com/data/unifi-os-server/5172-linux-x64-5.1.42-12e9e3cf-8f8b-4e54-928c-76b80a10c8a4.42-x64
```
Asennuksen voi myös tehdä komennolla:

```bash
wget https://fw-download.ubnt.com/data/unifi-os-server/5172-linux-x64-5.1.42-12e9e3cf-8f8b-4e54-928c-76b80a10c8a4.42-x64
```

> ⚠️ Tarkista ennen komentojen antamista sivulta `https://ui.com/download` asennustiedoston viimeisimmän version nimi.

5. Annetaan asennuspaketille suoritusoikeudet:
```bash
chmod +x /home/mikav/Lataukset/5172-linux-x64-5.1.42-12e9e3cf-8f8b-4e54-928c-76b80a10c8a4.42-x64
```
> ⚠️ tiedoston nimi voi olla erilainen, selvitä se ennen komennon antamista, esim. `ls`-komennolla. Voit kirjoittaa osan tiedoston nimen alusta ja painaa sarkain-näppäintä.

6. Suorita asennus Lataukset kansiosta tai, jos käytit `curl` tai `wget` -komentoa, hakemistosta, jossa olet:
```bash
./5172-linux-x64-5.1.42-12e9e3cf-8f8b-4e54-928c-76b80a10c8a4.42-x64
```
Asennuksen jälkeen nähdään seuraava ohje:
```
INFO 
    !!! INSTALLATION COMPLETE !!!
    To grant permission for a user to run 'uosserver' commands:
    -> Add the user to the 'uosserver' group:
       usermod -aG uosserver <username>
    -> Then log out and log back in for the changes to take effect.
    To get started with available commands, run:
       uosserver help
    
UniFi OS Server is running at: https://192.168.231.128:11443/
```
Asennuksen jälkeen palvelimeen voi avata yhteyden isäntäkäyttöjärjestelmästä käyttämällä virtuaalikoneen IP-osoitetta ja porttinumeroa. Palvelimella on itseallekirjoitettu varmenne, joten selain vaatii sivun hyväksymisen.

## UniFi OS Server -palvelimen käyttöönotto

Ensimmäisellä kerralla luodaan käyttäjätunnus ja salasana tai pelkkä salasana, mikäli ei haluta käyttää ulkopuolista verkkoa kirjautumiseen.

![Kuva käyttöönoton ensimmäisestä vaiheesta](https://github.com/Raision-seudun-koulutuskuntayhtyma/UnifiOsServerAsennus/blob/main/Docs/Pictures/Kuva1.png)

_Palvelimelle annetaan sopiva nimi._

![Käyttöönoton toinen vaihe](https://github.com/Raision-seudun-koulutuskuntayhtyma/UnifiOsServerAsennus/blob/main/Docs/Pictures/Kuva2.png)

_Määritellään sähköpostiosoite salasana tai pelkkä salasana, jos ei otetta etähallintaa mahdollistavaa Ubiquiti-tiliä käyttöön._

![Valmis palvelin](https://github.com/Raision-seudun-koulutuskuntayhtyma/UnifiOsServerAsennus/blob/main/Docs/Pictures/Kuva3.png)
_Valmiin palvelimen käyttöliittymä ilman tukiasemia_






