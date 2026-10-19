# Virtuaalikoneen asentaminen
Luodaan Debian 13 virtuaalikone oletusasetuksin.

| Asetus | Arvo |
|---|---|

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
4. Haetaan **UniFi OS Server** osoitteesta https://ui.com/download ja valitaan sivulta oikea versio (Linux AMD / x86)






