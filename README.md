# Dart pointtavle

En lille web-app til at holde styr på point, når man spiller dart. Hver spiller skal ramme hvert af de valgte felter et bestemt antal gange (normalt 3).

## Sådan får du den på telefonen

**iPhone (Safari):** åbn linket, tryk på Del-knappen og vælg **"Føj til hjemmeskærm"**.

**Android (Chrome):** åbn linket, tryk på menuen ⋮ og vælg **"Installer app"** eller **"Føj til startskærm"**.

Når appen først er åbnet én gang, virker den også uden internet. Stillingen gemmes på telefonen.

Appen tæller runder (hver tur er 3 pile), og under **Statistik** kan man se, hvor mange runder hvert spil tog, hvor mange pile hver spiller har kastet, hvor mange af dem der gav point, og conversion rate.

## Filer

- `index.html`: hele appen (HTML, CSS og JavaScript)
- `manifest.webmanifest`: navn, farver og ikoner til hjemmeskærmen
- `sw.js`: gemmer appen på telefonen, så den virker offline. Skift `VERSION`, når der udgives en ny version.
- `icons/`: app-ikoner
