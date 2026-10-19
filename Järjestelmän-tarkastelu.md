# UniFi OS Server -palvelun komentoja

Palvelimen tilaa voi tarkastella, kuten mitä tahansa palvelua `systemctl`-komentojen avulla:

Jos epäilet palvelun kaatuneen anna komento:

```bash
systemctl status uosserver
```
Jos palvelu ei ole käynnissä komento kertoo yleensä todennäköisen syyn, jonka jälkeen palvelua voi yrittää käynnistää uudelleen `restart` tai `start`-parametrin avulla.

Palvelu on Podman-kontti, johon voi muodostaa pääteyhteyden:
```bash
sudo -ui uosserver bash
```

> 💡 Sudo-komentojen antamista varten käyttäjä pitää lisätä sudoers-ryhmään `usermod -aG sudo mikav`, jossa `mikav` on käyttäjä, jolle oikeudet annetaan. Yleisenä turvallisuusohjeena kannattaa välttää toimintojen suorittamista `root`-käyttäjänä. 

Yleisesti tietoja konteista voi hakea esim. seuraavasti:

| Toiminto | Komento
|---|---|
Listaus konteista | ´podman ps -a`
Kontin käyttämät portit | `podman port uosserver`