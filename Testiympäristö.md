# Langattomien verkkojen testausympäristö
Ubiquitin tukiasemien testaamista varten luodaan testiverkko, jonhon sijoitetaan TCP/IP-verkon ydinpalvelut. Verkon ja sen palveluiden rakenne ilmenee seuraavasta kaaviosta:

![Periaatekaavio järjestelmän testaustaympäristöä varten](https://github.com/Raision-seudun-koulutuskuntayhtyma/UnifiOsServerAsennus/blob/main/Docs/Pictures/Periaatekaavio.png)

> 💡 Intanet-osoitesarjat, joita kuka tahansa voi käyttää omissa sisäisissä verkoisaan ovat: A-luokka 10.0.0.0, B-luokat 172.16-31.0.0 ja C-luokat 192.168.0-255.0. Rasekossa pitää kuitenkin varoa, ettei käytä tietohallinnon käytössä olevia osoitesarjoja, esim. 10-alkuisia IP-osoitteita tai 192.168-alkuisia osoitteita.