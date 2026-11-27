# Kezdj itt (minden LLM-ügynöknek: Claude Code, Codex, Antigravity, Cursor, ChatGPT)

Ez a repó **Mészáros Ágnes pszichológus egyoldalas, statikus bemutatkozó honlapja**. A fejlesztést Horváth Gábor végzi, a tartalom gazdája Ágnes. A munkamódszer a gaborhorvath.eu statikus oldaléval azonos.

1. A rendezett összefoglaló a Notion „Mészáros Ágnes honlap – Tudástár” gyűjtőoldalon van: https://app.notion.com/p/42585a35288f8179ad25e46865bbca94 (ott van a bemásolható indító szöveg is más kliensekhez).
2. Munka előtt olvasd el a projekt Tudástárának belépési pontját: `..\dokumentumok\Tudástár\00-KEZDO-OLVASD-EL.md` (a repón kívül, a munkakönyvtárban). Ami ott újabb, az felülírja ezt a fájlt és a Notion-összefoglalót.
3. Elsőbbség: Gábor aktuális kérése → ez a repó (`README.md`, `AGENTS.md`) és a közvetlen ellenőrzés → a Tudástár legfrissebb bejegyzése → a Notion-gyűjtőoldal. Ha tartós szabály, döntés vagy állapot változik, a Notion-oldalt is frissíteni kell.
4. Válaszolj magyarul, a köztes állapotjelentésekben is.

## Munkamódszer

- **Minden változtatás tiszta `main`-ből indított mellékágon** készül: `feature/…`, `fix/…`, `content/…`. Kockázatos kör előtt `elotte-<név>` címke a visszaállítási ponthoz. Ellenőrzés: `git status --short --branch`.
- **Látható változás előtt látványterv vagy magyar leírás**, és Gábor kifejezett „mehet”-je. A látványtervek a munkakönyvtár `latvanyterv\latvanyterv-<téma>\` mappájába kerülnek, nem a repóba.
- **Commit (a mellékágon is), merge, push, feltöltés és éles ellenőrzés Gáboré.** Az asszisztens felmér, a jóváhagyott kört helyben előkészíti, ellenőriz, dokumentál, és a végén magyar commitüzenet-javaslatot ír (rövid, `Co-Authored-By` sor nélkül, külön kódblokkban).
- Törlés, átrendezés, archiválás előtt mindig kérdezz rá konkrét listával.
- Minden kör dokumentálása: dátumozott napló a `..\dokumentumok\Tudástár\Claude Code\ÉÉÉÉ-HH-NN-rovid-tema.md` fájlba (más eszköz a saját mappájába), és egy rövid bejegyzés a `00-KEZDO-OLVASD-EL.md` elejére. Külön jelöld a helyi, commitolt, feltöltött és élőben ellenőrzött állapotot. Régi naplót ne írj át, javítás dátumozott kiegészítés.

## Tartalmi szabályok

- **Csak Ágnes által megadott vagy jóváhagyott tény kerülhet az oldalra**: végzettség, módszer, tagság, szám, cím, díj. Kitalálni tilos; ami hiányzik, az `[szögletes zárójeles]` helyőrző marad.
- A szakmai tájékoztató szövegek (első alkalom, elvárások, határok, etika, „ki kicsoda”, tanácsadás és terápia) **csak Ágnes szakmai lektorálása után** élesedhetnek.
- Megszólítás: a vázlat magázó; ha Ágnes tegezést kér, az egész oldalon egységesen kell átírni.
- Nincs időpontfoglaló és nincs kapcsolati űrlap: Ágnes e-mailben (Gmail) egyeztet, az oldal `mailto:` linket ad.

## Arculat (Ágnes kérése, 2026-11-27)

- Egyszerű, visszafogott, minimalista, egyetlen oldal.
- Színek: világos bézs, sötét okkerzöld, törtfehér, kevés rozsdabarna.
- **Tilos: kék, lila, rózsaszín, púderrózsaszín** – a böngésző alapértelmezéseiben is (linkszín, látogatott link, fókuszkeret, kijelölés, `accent-color`, mobilos koppintási kiemelés, `theme-color`). Új színt csak a meglévő színváltozókból használj.
- Nincs külső betű, szkript, CDN, analitika vagy süti megbeszélés nélkül (a betűk helyben, `assets/fonts/` alatt, licenccel).

## Minőségkapu

- **Asztali, tablet- és mobilnézetre egyaránt optimalizált legyen** (Gábor kérése, 2026-11-27). Mért szélességek: telefon 360, 390; tablet 768, 834 (álló), 1024, 1180 (fekvő); asztali 1280, 1440, 1920 px. Vízszintes túlcsordulás 0 px, konzolhiba 0.
- Akadálymentesség: szövegkontraszt legalább WCAG AA (4,5:1), érintési felület legalább 44 px, látható fókusz, `lang="hu"`, képek `alt` szövege, ugrólink a tartalomra, `prefers-reduced-motion`.
- Amit az emulátor nem tud (valódi telefon, régi böngésző), azt mondd ki őszintén.

## Titkok

Jelszó, hozzáférés, API-kulcs soha nem kerülhet a repóba, a naplóba vagy a Tudástárba.
