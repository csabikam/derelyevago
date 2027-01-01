# Derelyevágó

Böngészőben futó ügyességi játék: szeld le a tészta 80%-át egy perc alatt úgy, hogy a guruló cseresznye ne érjen a félkész vágáshoz.

## Indítás

Online: https://csabikam.github.io/derelyevago/

Vagy nyisd meg az `index.html` fájlt egy friss böngészőben. Telepíteni nem kell semmit.

## Irányítás

- **Billentyűzet:** nyilak vagy WASD, R újraindítás, P vagy Esc szünet
- **Telefon:** nyílgombok a képernyő alján, vagy húzd az ujjad a pályán

Egy nyomás elég: a kerék addig megy, amíg másik irányt nem adsz, vagy a pálya széléhez nem ér.

## Szabályok

- Ha a vágás széltől szélig ér, leesik az a darab, amelyiken nincs cseresznye.
- Vesztettél, ha a cseresznye a készülő vágáshoz ér, ha dióba vágsz, ha bezárod magad a saját vonaladba, vagy ha lejár az egy perc.
- Minden szint nehezebb az előzőnél: gyorsabb cseresznye, két új dió, majd még egy cseresznye váltja egymást.

A szint és a rekordok annak a böngészőnek a tárolójában maradnak, ahol játszol.

## Kód

Minden az `index.html` fájlban van, a függvények fölött megjegyzés írja le, mit csinálnak. A nehézséget a `plan`, az időt a `LIMIT`, a célt a `GOAL` állítja.
