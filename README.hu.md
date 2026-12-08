[English](README.md) · **Magyar**

# LinkyLinky – URL-rövidítő

Kisméretű, saját tárhelyen futtatható URL-rövidítő Netlifyon. Ez a tároló **Phil Hawksworth** [LinkyLinky](https://github.com/philhawksworth/linkylinky) projektjének másolata; a projektet ő írta (a 73 commitból 72-t, 2018 februárja és márciusa között). Az én egyetlen módosításom a `.env-sample` fájl egy szerkesztése 2018 decemberében.

![LinkyLinky képernyőkép](screenshot.jpg)

## Működés

1. Az oldal a hosszú URL-t elküldi egy Netlify Functionnek (`generate-route`).
2. A függvény az aktuális időből Hashids segítségével rövid kódot készít, és a párost a `routes` nevű Netlify-űrlap beküldéseként tárolja.
3. Egy build hook újraépíti az oldalt. Építéskor a `gulp get:routes` feladat a Netlify API-n keresztül beolvassa az összes űrlapbeküldést, és `302`-es átirányításként egy Netlify `_redirects` fájlba írja őket.
4. Amíg az új telepítés el nem készül, az oldal egy második függvénnyel (`get-route`) maga oldja fel a rövid kódot, és a böngészőben irányít át.

Az eredeti leírás szerint személyes használatra vagy néhány ezer rövid URL-re való, nagy vagy kereskedelmi oldalakra nem.

## Könyvtárszerkezet

```
src/pages/        HTML-oldalak (index, routes űrlapvázlat)
src/js/linky.js   kliensoldali űrlapkezelés és tartalék átirányítás
src/scss/         stílusok
src/lambda/       Netlify Functions: generate-route.js, get-route.js
gulpfile.js       építési feladatok (render, scss, js, get:routes, serve, watch)
netlify.toml      Netlify-építési beállítások
.env-sample       minta a helyi környezeti változókhoz
```

## Technológia

- Node.js Yarnnal, Gulp 3, Sass.
- `netlify-lambda`-val épített Netlify Functions (AWS Lambda), Netlify Forms és a Netlify API.
- Hashids a rövid kódokhoz; `request` és `dotenv`.

Az eszközlánc 2018-as, a mai Node.js-verziókon lehet, hogy nem telepíthető.

## Beállítás

Két környezeti változót kell megadni Netlifyon, illetve helyben egy `.env-sample` alapján készült `.env` fájlban:

- `ROUTES_FORM_ID` – a Netlify-oldal `routes` űrlapjának azonosítója.
- `API_AUTH` – Netlify személyes hozzáférési token az űrlapbeküldések olvasásához.

Ezután Netlifyon létre kell hozni egy build hookot, és minden új `routes`-beküldéskor meg kell hívni, hogy az új átirányítások kikerüljenek. Valódi tokent soha ne commitoljon.

## Futtatás

```sh
yarn install
yarn start   # gulp build, watch és helyi szerver
yarn build   # éles build a dist/ és functions/ mappába
```

A telepítés Netlifyon történik, amely a `yarn run build` parancsot futtatja, és a `dist/` mappát teszi közzé (lásd `netlify.toml`).

## Állapot

Archivált. Referenciának megőrizve, nem karbantartott.

## Licenc

Apache License 2.0, az eredeti projekttel azonosan. Lásd: [LICENSE](LICENSE). Az eredeti mű szerzői joga Phil Hawksworth-é.

## Szerzők

- Phil Hawksworth – a LinkyLinky eredeti szerzője
- Bozsik Armand Viktor – ez a másolat
