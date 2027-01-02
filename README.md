# Derelyevágó

Böngészőben futó ügyességi játék: szeld le a tészta nagy részét egy perc alatt úgy, hogy a guruló nasi ne érjen a félkész vágáshoz.

## Indítás

Online: https://csabikam.github.io/derelyevago/

Vagy nyisd meg az `index.html` fájlt egy friss böngészőben. Telepíteni nem kell semmit.

## Irányítás

- **Billentyűzet:** nyilak vagy WASD, R újraindítás, P vagy Esc szünet
- **Telefon:** nyílgombok a képernyő alján, vagy húzd az ujjad a pályán

Egy nyomás elég, a vágó magától megy tovább. Megállítani a piros gombbal, szóközzel vagy a pályára koppintva lehet; vágás közben a visszafelé nyíl is fékez. A levágott területen a megmaradt tészta szélén halad, és a végén megáll; a tésztába csak külön nyomásra vág bele.

## Méret

A kezdőkártyán csúszkával állítható, mekkora legyen minden a pályán (kicsi, kisebb, közepes, nagyobb, nagy). A kódban: `SIZES`.

## Szabályok

- Ha a vágás széltől szélig ér, leesik az a darab, amelyiken nincs nasi.
- Vesztettél, ha a nasi a készülő vágáshoz ér, ha akadályba vagy fémlemezbe vágsz, ha bezárod magad a saját vonaladba, vagy ha lejár az egy perc.
- A cél az 1. szinten a tészta 80%-a, és szintenként egyenletesen csökken, a 100.-on már csak 65%.
- Négyféle nasi gurul: cukorka, cseresznye, eper és csoki. Minél nagyobb, annál lassabb (a kódban: `SWEETS`).
- 100 szint van, mindegyik gyorsabb az előzőnél. Tízszintenként új akadály jön (5., 15., 25...), húszanként az egyik óriásira nő (20., 40...), a 8., 37. és 67. szinten pedig még egy nasi.
- Teleportkapus szintek: a 11.-től minden 1-re és 8-ra végződő szint, és a 100. Ami az egyik kapun kigurul, a szemköztin jön vissza. 50 fölött két pár kapu van. Ha az egyik végénél levágod a tésztát, a kapu bezárul.
- A 3-ra és 6-ra végződő szinteken a 13.-tól felváltva jön:
  - **lekvárfolt** (13., 16., 43., 46.): a vágó lelassul benne
  - **guruló dió** (23., 26., 53., 56.): bukta, ha a vágáshoz vagy a vágóhoz ér; a leeső darabbal leesik
  - **hangya** (33., 36., 63., 66.): a vonalon fut a vágó után, és ha utoléri, bukta
  - 73-tól ezek keverékei, 93-on és 96-on mindhárom
- A 9. szinttől minden 4-re és 9-re végződő szinten fémlemez is van: a nasi átgurul rajta, de ha belevágsz, bukta. Ha olyan darabon van, ami leesik, vele esik.
- Az akadály lehet dió, vas csavaranya vagy fűrészlap: mindről visszapattan a nasi, és mindegyikbe belevágni bukta.
- A 4-re végződő szinteken (14.-től) búvólemez is van: a nasi bebújik alá, pár másodpercig ott pattog, aztán kijön.
- A 2-re és 7-re végződő szinteken (12.-től, a 37. és 67. kivételével) paradicsom gurul, és konzervdoboz van a pályán: a paradicsom a nyitott végén begurul, bent nem látszik, és szabályos visszapattanással jön ki.
- A 3. szinttől bónuszok jelennek meg a tésztán, 12 másodpercig vehetők fel a vágóval:
  - **villám:** a szint végéig gyorsabb a vágó
  - **hópehely:** 8 másodpercig lassabb minden, ami gurul
  - **óra:** +10 másodperc
  - **pajzs:** egy bukást kivéd, a vágó visszakerül a vonal elejére
  - **bomba:** kerek lyukat robbant a tésztába, a közeli akadályokkal együtt
  - **mágnes:** 7 másodpercig a vágótól legtávolabbi részre húzza a gyümölcsöket
  - **szellem:** 6 másodpercig a gyümölcsök átgurulnak a félkész vágáson
  - **turbó:** a vágó és a gyümölcsök is 2× (6 másodpercig) vagy 3× (4 másodpercig) gyorsabbak, az óra nem
  - **ragasztó:** folt marad a helyén 20 másodpercig; amelyik gyümölcs hozzáér, 6 másodpercre beleragad
  - **csípős paprika** (piros korong, csapda): 5 másodpercre minden felgyorsul
- A vágóeszköz minden szinten más, hat szint alatt mindegyik sorra kerül: **derelyevágó** (alap), **kés** (egyenesen haladva gyorsul), **lézer** (előre mutatja, hova érsz; piros X, ha bukta lenne), **penge** (végig gyors), **olló** (szabadon kanyarodik: amíg nyomod a nyilat, fordul, ha elengeded, egyenesen megy tovább, ferdén is), **diótörő** (feltöri a diókat, a guruló diót is; a vas és a fűrészlap neki is bukta). A kódban: `TOOLS` és `ORDER`.
- **Szuperelemek:** átlagosan minden tizenkettedik bónusz ilyen, nagy arany korong.
  - **atombomba:** a meglévő tészta fele darabokban lerobban; legalább egy nasi megmarad, a többi vele együtt leesik
  - **patkány:** megeszi a nasikat, a diókat és a lekvárt (az utolsó nasiba csak beleharap, az kisebb és lassabb lesz), aztán kiül egy sarokba integetni
  - **gravitációs gomb:** a pálya végéig minden leesik; a nasik és a kerek akadályok a földön csak jobbra-balra gurulnak
- **Terelőlemez** minden harmadik szinten (3., 6., 9....): horog alakú fémfal. A nasi begurul a nyílásán, és egy ideig bent pattog; ilyenkor érdemes levágni a többit. Ha belevágsz, bukta, kivéve a **lézert** és az **ollót**: azok átvágják a fémet. A kódban: `makeTrap`.
- **Aknák** a 17. szinttől minden harmadik pályán (60 fölött kettő): ha átmész rajtuk a vágóval, a rajtuk lévő számnak megfelelő sugarú körben minden akadályt lerobbantanak, a tésztát nem.
- Minden 10. szinten főellenség van: egy óriásparadicsom, amely minden vágástól összemegy, de egyre gyorsabb. Minden sikeres vágás után beszól valamit (a kódban: `TAUNTS`).
- **Pontok:** a nagyobb szelet többet ér, a hat másodpercen belüli újabb vágás szorzót ad (legfeljebb ×5), a hajszálon múlt vágás +50, és a megmaradt idő is számít.
- **Csillagok:** egy a győzelemért, egy a gyorsaságért, egy a kevés vágásért. A feltételeket a `goals` állítja.
- **Témapályák:** minden ötödik szintnek saját témája van (háttér, tészta, gurulók, akadályok, a főellenség jelmeze). A kódban: `THEMES` és `THEME_AT`.
- Minden szint más mintás terítőn játszódik, tizenkét háttér váltja egymást (a kódban: `CLOTHS`).
- A legelső még nem teljesített szintnél legfeljebb 3 szinttel lehet előrébb menni: a 84. szinthez például a 80.-at is teljesíteni kell. A kódban: `AHEAD`.
- A fejlécben az „1 / 100 ▾” gombra (vagy a kártyákon a szint nevére) nyomva megnyílik a pályaválasztó.

A szint és a rekordok annak a böngészőnek a tárolójában maradnak, ahol játszol.

## Zene

A háttérzenéket a `zene` mappába kell tenni, és az `index.html` `TRACKS` listájába beírni. Szintenként váltják egymást.

## Kód

Minden az `index.html` fájlban van, a függvények fölött megjegyzés írja le, mit csinálnak. A nehézséget a `plan`, az időt a `LIMIT`, a célt a `goalOf` állítja.
